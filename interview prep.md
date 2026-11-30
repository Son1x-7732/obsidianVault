Kilo is a terminal text editor in about a thousand lines of C99 with no dependencies. It puts the terminal into raw mode with `termios` for key-by-key input, and restores it with `atexit`. Text is stored as an array of rows, each with a raw and a rendered version for tab handling. To avoid flicker, each frame is built in an append buffer and flushed with a single `write`. Syntax highlighting runs a per-line state machine, with an open-comment flag that propagates for multi-line comments.

These eight questions are essentially testing whether you understand the engineering decisions behind Kilo, rather than whether you can simply explain what its functions do.

I'll explain each one in three parts:

1. **The underlying concept:** What actually happens at the OS or terminal level?
    
2. **Why Kilo made that decision:** What problem does it solve?
    
3. **Interview understanding:** What follow-up questions might an evaluator ask?
    

Let's go one by one.

# **Q1. Why didn't you use** `ncurses`**? What did you learn by avoiding it?**

## **1. What is ncurses?**

A terminal user-interface library

[How to Use the htop Command on Linux](https://images.openai.com/static-rsc-4/e_ry4nvgczN07GUq3sXFsj84jkPsr4DuUTUuv5Lb0ixCHaAjY8pEToVLtIYKiZ9RyAiSims3SHoHph2-S8GVILWOSxcl9xUHt4vhQGIL0ps39KBSPr96w68LlBnoC-SZ7M4rmXezMoimvyvyJ2bjml1RTZR5HAVFQ5ljY14zYkI?purpose=inline)

[yahoo.com](https://www.yahoo.com/tech/htop-command-linux-151512767.html?utm_source=chatgpt.com)

Imagine you want to build a terminal-based text editor.

You need to handle several things:

- Detect keyboard input.
    
- Move the cursor.
    
- Change text colours.
    
- Clear parts of the screen.
    
- Handle terminal resizing.
    
- Manage different terminal capabilities.
    

You could implement all of these yourself, or use a library that already provides them.

That's what ncurses does.

It provides a higher-level API for terminal applications.

For example, with ncurses, you can write:

```
initscr();

mvprintw(5, 10, "Hello World");

refresh();

endwin();
```

Let's understand these functions:

|Function|Purpose|
|---|---|
|`initscr()`|Initializes the terminal screen|
|`mvprintw()`|Prints text at a specified position|
|`refresh()`|Updates the terminal display|
|`endwin()`|Restores the terminal to its previous state|

Notice something?

You don't have to manually write ANSI escape sequences to move the cursor or print at a particular position.

ncurses handles much of that for you.

## **2. What did Kilo do instead?**

Kilo avoided this abstraction and implemented terminal handling directly using two important mechanisms.

**A.** `termios`

This is a POSIX terminal interface that lets you configure terminal behaviour.

For example:

```
tcgetattr(STDIN_FILENO, &orig_termios);
```

Reads the existing terminal configuration.

```
tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
```

Applies the modified configuration.

Using `termios`, Kilo controls:

- Whether typed characters are automatically echoed.
    
- Whether input is received line by line.
    
- Whether Ctrl+C generates a signal.
    
- Whether Ctrl+S and Ctrl+Q trigger flow control.
    

**B. VT100/ANSI escape sequences**

These are special character sequences that instruct the terminal to perform operations.

For example:

```
printf("\x1b[H");
```

Moves the cursor to the top-left.

```
printf("\x1b[2J");
```

Clears the screen.

```
printf("\x1b[?25l");
```

Hides the cursor.

So Kilo directly controls the terminal instead of relying on ncurses.

## **3. What did you learn by avoiding ncurses?**

You learned what happens underneath terminal UI libraries.

For example:

|Concept|What you learned|
|---|---|
|Canonical mode|Why input normally waits for Enter|
|Echo|Why typed characters automatically appear|
|Signals|How Ctrl+C can generate SIGINT|
|Software flow control|Why Ctrl+S and Ctrl+Q have special meanings|
|Escape sequences|How terminals receive cursor and display instructions|
|Screen buffering|How to construct and send complete screen updates|

**Interview takeaway:**

You didn't avoid ncurses because it's bad. You avoided it because you wanted to understand how terminal applications work at a lower level.

One additional point: ncurses is useful when building complex terminal interfaces, especially when supporting many terminal types. Direct ANSI handling is simpler for a small editor but means you take responsibility for terminal compatibility yourself.

# **Q2. What happens if the user presses Ctrl+C or the program crashes in raw mode?**

This question tests your understanding of terminal signals, raw mode and cleanup.

Let's first understand what raw mode actually changes.

## **1. What happens when Ctrl+C is pressed normally?**

In a conventional terminal:

```
You press Ctrl+C
       |
       v
Terminal driver recognizes Ctrl+C
       |
       v
Generates SIGINT
       |
       v
Program receives SIGINT
       |
       v
Program terminates (default behaviour)
```

What is SIGINT?

SIGINT stands for _Signal Interrupt_.

It's a signal sent to a process to indicate that the user wants to interrupt it.

For example, when you run:

```
ping google.com
```

And press Ctrl+C, the process normally receives SIGINT and terminates.

## **2. What changes when Kilo disables ISIG?**

Remember:

```
raw.c_lflag &= ~(ISIG);
```

`ISIG` controls whether special input characters generate signals.

When disabled, Ctrl+C is no longer interpreted as the terminal's interrupt character.

Instead, Kilo receives its byte value:

```
Ctrl+C = 0x03 = 3
```

Kilo can then decide what to do with it.

For example:

```
if (c == CTRL_KEY('c')) {
    // Ignore or handle Ctrl+C
}
```

This means Ctrl+C doesn't automatically terminate the editor.

But there's an important distinction:

**Disabling ISIG does not make the program immune to signals.**

Other processes can still send signals using mechanisms such as `kill()`.

## **3. What if the program exits normally?**

Suppose you press Ctrl+Q.

Kilo needs to restore the terminal to its original configuration.

Otherwise, your terminal might remain in raw mode.

Imagine exiting Kilo and returning to your shell, but:

- Typed characters don't appear.
    
- Enter behaves strangely.
    
- Ctrl+C doesn't work normally.
    
- Input handling is broken.
    

That would be a bad experience.

Kilo solves this using `atexit()`.

```
atexit(editorAtExit);
```

What does `atexit()` do?

It registers a function that will execute when the program terminates normally through mechanisms such as returning from `main()` or calling `exit()`.

The cleanup function is conceptually:

```
void editorAtExit(void) {
    tcsetattr(
        STDIN_FILENO,
        TCSAFLUSH,
        &orig_termios
    );
}
```

Here:

- `orig_termios` stores the original terminal settings.
    
- `tcsetattr()` restores them.
    
- `TCSAFLUSH` applies the changes after pending output is transmitted and discards unread input.
    

**Normal exit sequence**

User presses Ctrl+Q

Editor decides to quit

Program calls exit()

**atexit(editorAtExit) executes**

Original terminal settings restored

## **4. What if the program crashes?**

This is where `atexit()` has limitations.

It doesn't execute for every possible termination.

|Termination method|Does atexit execute?|
|---|---|
|Returning from `main()`|Yes|
|Calling `exit()`|Yes|
|Calling `_exit()`|No|
|SIGKILL|No|
|Unhandled SIGSEGV|No|
|Power failure|No|

Let's understand the two important cases.

**SIGKILL**

You cannot catch, block or handle SIGKILL.

For example:

```
kill -9 PID
```

The operating system terminates the process immediately.

It doesn't give the program an opportunity to clean up.

**SIGSEGV**

This occurs when a program performs an invalid memory access, such as dereferencing an invalid pointer.

An unhandled segmentation fault normally terminates the program without running its registered `atexit()` functions.

## **5. How could you improve this?**

You could install signal handlers for catchable signals.

For example:

```
signal(SIGTERM, handleSigTerm);
```

A handler could restore the terminal before terminating the program.

However, there is an important advanced concept here:

`tcsetattr()` is not guaranteed to be async-signal-safe, so calling it directly inside an asynchronous signal handler is not a fully robust solution.

A production-quality design would need careful signal handling, potentially using a self-pipe or another mechanism to notify the main event loop, where cleanup can happen safely.

**Interview takeaway:** `atexit()` protects normal exit paths, but it cannot guarantee terminal restoration after crashes, SIGKILL or sudden system failure.

Also, restoring terminal settings does not recover unsaved document changes. These are two separate concerns.

# **Q3. Why did you disable OPOST and IXON specifically?**

This question tests whether you understand the difference between input processing and output processing.

These two flags belong to different parts of the terminal configuration.

## **1. Understanding IXON**

`IXON` is an input flag (`c_iflag`) that enables software flow control.

What is software flow control?

It's a mechanism that allows a terminal to pause and resume output using special keyboard characters.

Traditionally:

- Ctrl+S pauses terminal output.
    
- Ctrl+Q resumes terminal output.
    

These are called XOFF and XON respectively.

Imagine you're running a program that prints thousands of lines:

```
yes
```

If you press Ctrl+S, the terminal can pause displaying the output.

Press Ctrl+Q, and output resumes.

This behaviour is controlled by IXON.

Now consider Kilo.

Kilo wants:

```
Ctrl+S = Save
Ctrl+Q = Quit
```

But if IXON is enabled, the terminal driver might intercept these keys before Kilo receives them.

That's a conflict.

So Kilo disables IXON:

```
raw.c_iflag &= ~(IXON);
```

Now Ctrl+S and Ctrl+Q can reach the editor as ordinary input bytes.

## **2. Understanding OPOST**

`OPOST` is an output flag (`c_oflag`).

It controls whether the terminal driver performs output post-processing.

One important transformation is newline conversion through `ONLCR`.

When enabled:

```
\n  →  \r\n
```

Let's understand why this matters.

A terminal has two separate cursor movements:

- Carriage Return (`\r`): Move to the beginning of the current line.
    
- Line Feed (`\n`): Move down one line.
    

Suppose Kilo prints:

```
printf("Hello\nWorld\n");
```

With automatic newline conversion, the terminal driver can convert each `\n` into `\r\n`.

But Kilo wants predictable output.

It explicitly sends:

```
printf("Hello\r\nWorld\r\n");
```

So it disables:

```
raw.c_oflag &= ~(OPOST);
```

Now automatic output transformations are disabled.

**Difference between the two flags**

IXON — Input processing

**Controls software flow control.**

Prevents Ctrl+S and Ctrl+Q from being intercepted for pause/resume.

OPOST — Output processing

**Controls output transformations.**

Allows Kilo to explicitly manage terminal output characters.

### **Interview takeaway**

IXON gives Kilo control over keyboard shortcuts, while OPOST gives Kilo control over how output characters are transmitted.

A useful follow-up fact: disabling OPOST disables all output post-processing, not just newline conversion. `ONLCR` is a separate flag that controls the specific newline-to-carriage-return-plus-line-feed transformation.

# **Q4. Why store two strings (**`chars` **and** `render`**) in erow instead of one?**

We discussed this earlier, but let's understand the architectural reasoning.

## **1. The fundamental problem: Logical characters vs visual columns**

Consider this line:

```
Hello\tWorld
```

The `\t` represents one tab character.

In the original file:

```
chars = "Hello\tWorld"
size  = 11
```

But on the terminal, a tab occupies multiple visual columns.

Assuming tab stops every eight columns:

```
Hello   World
```

The rendered representation becomes:

```
render = "Hello   World"
rsize  = 14
```

Why does this matter?

Because the editor needs two different things:

1. Preserve the actual file content.
    
2. Display text at predictable screen positions.
    

If you only store `chars`, rendering and horizontal scrolling become more complicated.

If you only store `render`, you lose the original tab character.

## **2. How does this affect saving?**

Suppose you open:

```
int main() {
	printf("Hello");
}
```

The indentation contains a tab.

Kilo expands the tab for display, but it must not permanently replace the tab with spaces.

Otherwise, saving would modify the original formatting.

Therefore:

```
chars  → Used for saving.
render → Used for displaying.
```

## **3. How does this affect cursor positioning?**

This is another important reason.

Suppose:

```
chars:  ab\tcd
render: ab      cd
```

The character `c` has:

- Original character index: 3.
    
- Rendered screen column: 8.
    

If you use the original character index to position the terminal cursor, it will appear in the wrong location.

That's why Kilo uses:

```
editorRowCxToRx()
```

It converts the original character position into the rendered column.

### **Interview takeaway**

This is an example of separating data representation from presentation representation.

The same principle appears in many software systems:

- Databases store structured values separately from their UI formatting.
    
- Browsers maintain document structure separately from rendered layout.
    
- Text editors maintain original text separately from display metadata.
    

**Follow-up question: Could you store everything in one string and calculate tab positions dynamically?**

Yes. That's possible. But maintaining a separate rendered representation makes repeated screen drawing and horizontal scrolling easier at the cost of additional memory.

# **Q5. Why use an append buffer (**`abuf`**) and one write() instead of printf() per line?**

This question tests your understanding of system calls, buffering and terminal rendering.

## **1. What is the problem with repeated writes?**

Suppose your terminal has:

- 20 document rows.
    
- 1 status bar.
    
- 1 message bar.
    
- Cursor positioning commands.
    
- Formatting commands.
    

If Kilo writes each component separately, it might perform dozens of output operations per screen refresh.

For example:

```
write(STDOUT_FILENO, line1, len1);
write(STDOUT_FILENO, line2, len2);
write(STDOUT_FILENO, line3, len3);
write(STDOUT_FILENO, status, status_len);
```

Every `write()` is a system call.

What is a system call?

It's the mechanism through which a user-space program requests a service from the operating system kernel.

A normal function call stays within your program's execution environment.

A system call crosses into the kernel to request an operation.

System calls have overhead, so performing hundreds of small writes is generally less efficient than batching output.

## **2. What does abuf solve?**

Kilo accumulates all the output in memory first.

For example:

```
abAppend(&ab, line1, len1);
abAppend(&ab, line2, len2);
abAppend(&ab, status, status_len);
```

Nothing is sent to the terminal yet.

Finally:

```
write(STDOUT_FILENO, ab.b, ab.len);
```

One write request sends the accumulated frame.

**Repeated writes**

Line 1

write()

Line 2

write()

Status bar

write()

Cursor commands

write()

Multiple system calls

**Buffered rendering**

Line 1 + Line 2 + Status + Cursor commands

Accumulated in abuf

**One write() request**

## **3. Does one write guarantee an atomic screen update?**

Here's an important correction to the proposed interview answer.

Strictly speaking, **one** `write()` **does not guarantee an atomic screen update.**

Why?

Because:

- `write()` can return after writing fewer bytes than requested.
    
- The terminal emulator processes the received bytes sequentially.
    
- Other output sources could potentially interleave.
    
- There is no general guarantee that a terminal paints the entire frame simultaneously.
    

For example:

```
write(fd, buffer, len);
```

The return value might be smaller than `len`.

A robust implementation should handle partial writes:

```
size_t written = 0;

while (written < len) {
    ssize_t n = write(fd, buffer + written, len - written);

    if (n <= 0) {
        // Handle error or interruption
        break;
    }

    written += n;
}
```

Kilo's append buffer primarily provides:

- Fewer system calls.
    
- Less output overhead.
    
- Reduced exposure to intermediate screen states.
    
- More predictable frame construction.
    

It is better to describe this as **batched rendering**, rather than guaranteed atomic rendering.

## **4. Why use ESC[0K instead of ESC****[2J?**

Remember:

```
ESC[2J
```

Clears the entire screen.

Whereas:

```
ESC[0K
```

Clears from the current cursor position to the end of the current line.

Suppose the previous frame contains:

```
Hello World, welcome to Kilo
```

You change it to:

```
Hi
```

If you only write `Hi`, the remaining old characters could stay visible.

Using `ESC[0K` clears the remainder of the line.

This allows Kilo to redraw the relevant screen regions without repeatedly clearing the entire display.

### **Interview takeaway**

The append buffer batches the entire screen output into one prepared frame. It reduces system-call overhead and helps prevent visible partial updates, although a single write is not a formal guarantee of atomic display.

# **Q6. How do you handle terminal resizing?**

This question tests your understanding of Unix signals and terminal dimensions.

## **1. What happens when the terminal is resized?**

Imagine your editor is running in a terminal with dimensions:

```
80 columns × 24 rows
```

Now you maximize the terminal.

Its dimensions change:

```
150 columns × 45 rows
```

Kilo must know about this change.

Otherwise:

- The old screen dimensions remain in memory.
    
- The renderer draws using incorrect dimensions.
    
- The cursor might be placed outside the visible area.
    
- Text may be clipped or incorrectly positioned.
    

## **2. What is SIGWINCH?**

Unix-like systems provide a signal called:

`SIGWINCH` = Signal Window Change.

The terminal sends this signal to the foreground process group when the terminal window size changes.

Kilo registers a handler:

```
signal(SIGWINCH, handleSigWinCh);
```

Conceptually:

```
User resizes terminal
       |
       v
Terminal dimensions change
       |
       v
SIGWINCH generated
       |
       v
Kilo receives notification
       |
       v
Recalculate screen dimensions
       |
       v
Redraw screen
```

## **3. How does Kilo discover the new dimensions?**

It uses `ioctl()`.

What is ioctl?

It is a system call used to perform device-specific or terminal-specific control operations.

Kilo uses:

```
struct winsize ws;

ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws);
```

The `winsize` structure contains:

```
struct winsize {
    unsigned short ws_row;
    unsigned short ws_col;
    unsigned short ws_xpixel;
    unsigned short ws_ypixel;
};
```

The important fields are:

|Field|Meaning|
|---|---|
|`ws_row`|Number of terminal rows|
|`ws_col`|Number of terminal columns|
|`ws_xpixel`|Terminal width in pixels|
|`ws_ypixel`|Terminal height in pixels|

For example:

```
ws.ws_row = 45;
ws.ws_col = 150;
```

Kilo can now update its screen dimensions.

## **4. What if ioctl() fails?**

The original Kilo implementation has another technique.

It can request the cursor position using:

```
ESC[6n
```

This is called Device Status Report (DSR).

The terminal responds with something like:

```
ESC[24;80R
```

Meaning the cursor is currently at row 24, column 80.

Kilo can use this response to help determine the terminal dimensions when combined with its cursor-positioning query.

This is a terminal-protocol fallback, not a replacement for `ioctl()` in every situation.

## **5. What happens after resizing?**

Kilo needs to:

1. Update `E.screenrows`.
    
2. Update `E.screencols`.
    
3. Recalculate the visible viewport.
    
4. Ensure the cursor is visible and within valid bounds.
    
5. Redraw the screen.
    

There is one advanced implementation detail worth knowing.

Signal handlers should generally do very little work because many functions aren't safe to call inside an asynchronous signal handler.

A robust approach is to let the handler set a flag:

```
volatile sig_atomic_t resized = 0;

void handleSigWinCh(int sig) {
    resized = 1;
}
```

Then the normal event loop checks that flag and performs the actual resizing and redraw.

This avoids performing complex operations inside the signal handler.

### **Interview takeaway**

Kilo uses SIGWINCH to detect terminal resizing and ioctl with TIOCGWINSZ to retrieve the new dimensions. It then updates its viewport and redraws the interface.

# **Q7. What is a limitation or trade-off of your current erow array design?**

This is a data structures question disguised as a project question.

The evaluator wants to know whether you understand why your current data structure works and where it stops scaling.

## **1. How does Kilo store rows?**

Kilo uses a dynamic array:

```
erow *row;
int numrows;
```

Imagine a file with five lines.

Its memory representation is conceptually:

**E.row — Contiguous array**

row[0]

Hello

row[1]

World

row[2]

Welcome

row[3]

to Kilo

row[4]

Goodbye

Each array element stores an erow structure. The actual chars and render buffers are separately allocated.

What are the advantages?

### **A. Fast random access**

Suppose you want to access line 400.

```
E.row[400];
```

Array indexing is O(1).

You don't need to traverse the previous 399 lines.

This is particularly useful when rendering a viewport because Kilo can directly access the visible rows.

### **B. Simple implementation**

Dynamic arrays are relatively straightforward to manage.

You can:

- Access rows by index.
    
- Iterate over rows.
    
- Insert rows.
    
- Delete rows.
    
- Resize the array using `realloc()`.
    

For a small text editor, this is a reasonable design.

## **2. What is the disadvantage?**

Consider inserting a new line at index 2.

Before:

```
0: Hello
1: World
2: Welcome
3: Goodbye
```

After insertion:

```
0: Hello
1: World
2: NEW LINE
3: Welcome
4: Goodbye
```

The existing elements after index 2 must move.

Kilo uses `memmove()` to shift the row structures.

Conceptually:

```
memmove(
    &E.row[at + 1],
    &E.row[at],
    sizeof(erow) * (E.numrows - at)
);
```

The number of structures shifted depends on where you insert the row.

If you insert at the beginning of a document with 10,000 rows, nearly all 10,000 row structures need to move.

Therefore:

\[ T(n) = O(n) \]

Similarly, deleting a row requires shifting subsequent structures left.

**Important:** This moves the `erow` structures (including their pointers), not the actual separately allocated contents of every line.

## **3. What happens with very large files?**

Suppose you're editing a 500 MB source or log file.

There are additional limitations:

- The entire document is loaded into memory.
    
- Every row has its own allocations.
    
- Inserting lines can require large memory movements.
    
- Very long lines can make editing and rendering expensive.
    
- Repeated memory reallocations can introduce overhead.
    

Kilo is designed as a small educational editor, not a replacement for a highly optimized editor designed to handle enormous files.

## **4. What alternatives could improve this?**

Two important data structures are gap buffers and ropes.

### **A. Gap Buffer**

[Writing a Programmers Editor (DS/Gapbuffer) - Part 2 - Self dot send (Computing Blog)](https://images.openai.com/static-rsc-4/mrG7-A_8gdeEJZ7G5ALaweKF-ZpcdO2zp0EQQFDPU46VGTrc34CNyOvkpd9BMN_wX85x_q-vlEhFDY1LM7ZvIN9ya1KxznJxamebSBN9VsFy0gRLhlC4d1OzSz2Q4ICIA5xE4HEBvespudPwGslVLURAPddPQ5qPTqTaEJi3KQU?purpose=inline)

[selfdotsend.com](https://selfdotsend.com/blog/2018/08/11/writing-a-programmers-editor-%28datastructure%29---part-2/?utm_source=chatgpt.com)

A gap buffer maintains an unused region of memory (the gap) at the current editing position.

Imagine:

```
Before:
HelloWorld

After creating a gap:
Hello_____World
```

The underscores represent unused memory.

If you insert a character at the gap, you don't need to shift the entire document.

You simply write into the gap.

For example:

```
Hello_____World
     |
     v
Hello_____World
```

After inserting a space:

```
Hello ____World
```

The gap shrinks as you insert characters.

When the gap becomes empty, the buffer can be enlarged.

**Advantage:** Very efficient for repeated editing near the cursor.

**Disadvantage:** Moving the cursor far away requires moving the gap, which can be expensive.

A gap buffer is a natural choice for a small text editor.

### **B. Rope**

[Rope Data Structure. Learn about the rather unknown data… | by Umang Agarwal | Underrated Data Structures and Algorithms | Medium](https://images.openai.com/static-rsc-4/shqt-5aFm4ugRYiJpb4mpHSERySNqEn-GT9qM6L4BxD8b2Mfeq3GQ1_g99pFd8NHbflGR3yp7OTe8VQpRfIW6ITsm3tO-EfI7D_D8pazf1tbxJjQt-Kx3efYshJTW5SCuJTP9Z9pL7rF4dxrdBkOYmr2H2ukgdl9Gk2UkMdqie4?purpose=inline)

[medium.com](https://medium.com/underrated-data-structures-and-algorithms/rope-data-structure-e623d7862137?utm_source=chatgpt.com)

A rope represents text using a tree-like structure rather than one large contiguous string.

For example:

```
             Root
            /    \
        "Hello"  "World"
```

Each leaf stores a piece of text.

The tree maintains information about the length of its subtrees, allowing efficient navigation and editing.

**Advantages:**

- Efficient insertion and deletion in large documents.
    
- Avoids repeatedly moving enormous contiguous strings.
    
- Can share or concatenate text segments efficiently.
    

**Disadvantages:**

- More complicated implementation.
    
- Requires tree balancing or another strategy to maintain performance.
    
- Additional metadata and pointer overhead.
    

## **5. What about abAppend() calling realloc every time?**

This is another performance trade-off.

Kilo's append buffer can grow by exactly the amount being appended.

For example:

```
realloc(ab->b, ab->len + len);
```

If this is called hundreds of times while constructing a frame, it may cause many reallocations.

A better approach is to maintain two variables:

```
int len;
int capacity;
```

Instead of allocating exactly the required size each time, double the capacity when necessary:

```
if (len + additional > capacity) {
    capacity *= 2;
}
```

This is called **geometric capacity growth**.

It gives amortized O(1) append operations, assuming the usual dynamic-array model.

### **Interview takeaway**

The current row-array design is simple and provides O(1) random row access, but inserting and deleting rows can cost O(n). For larger documents, a gap buffer or rope could provide better editing performance. Similarly, geometric growth would make the append buffer more efficient.

# **Q8. How is saving a file made safer, and how could it be even safer?**

This is arguably the most important reliability question in the list.

It tests whether you understand what happens when saving fails halfway through.

## **1. How does Kilo currently save?**

Let's recall the sequence.

Suppose the original file contains:

```
Hello World
Welcome to Kilo
```

You've edited it to:

```
Hi
Welcome
```

Kilo first converts the rows into a single buffer.

```
char *buf = editorRowsToString(&len);
```

Then it opens the file:

```
int fd = open(
    filename,
    O_RDWR | O_CREAT,
    0644
);
```

Then truncates it:

```
ftruncate(fd, len);
```

Finally:

```
write(fd, buf, len);
```

And resets:

```
E.dirty = 0;
```

This works under normal conditions.

But consider what happens if something goes wrong.

## **2. The dangerous situation: Failure after ftruncate()**

Suppose your original file contains:

```
This is my important project containing 10,000 lines...
```

Kilo wants to save the updated content.

It executes:

```
ftruncate(fd, 100);
```

The original file is immediately reduced to 100 bytes.

Now imagine the subsequent `write()` fails because the disk is full or an I/O error occurs.

What happens?

The old file has already been truncated.

The new content was not completely written.

Your original file may now be permanently damaged.

Potential data loss

**Current saving approach**

Original file (10,000 bytes)

**ftruncate(fd, 100)**

Old contents beyond 100 bytes are discarded

**write() fails**

New content is not fully saved

**Original content is lost**

This is the weakness of the current approach.

## **3. How could we improve it? Atomic saving**

A common solution is to write the new document into a temporary file first.

Instead of immediately modifying the original file, Kilo prepares a completely new file.

For example:

```
Original:
hello.txt

Temporary:
hello.txt.tmp
```

The process becomes:

**Step 1: Create a temporary file**

```
int fd = open(
    "hello.txt.tmp",
    O_WRONLY | O_CREAT | O_TRUNC,
    0644
);
```

**Step 2: Write the complete new content**

```
write(fd, buf, len);
```

In a robust implementation, you must loop until all bytes are written and handle interruptions and errors.

**Step 3: Synchronize and close**

```
fsync(fd);
close(fd);
```

`fsync()` requests that the file's modified data and required metadata be transferred to the underlying storage device.

**Step 4: Rename the temporary file**

```
rename("hello.txt.tmp", "hello.txt");
```

On the same filesystem, replacing the destination through `rename()` is atomic with respect to directory visibility: observers see either the old filename target or the new one, not a half-renamed state.

Safer saving strategy

**Atomic replacement workflow**

Original file remains untouched

Create temporary file

Write complete updated content

fsync() and close()

**rename() temporary file over original**

**New version replaces old version**

If writing the temporary file fails, the original file remains untouched.

That's the main benefit.

## **4. What does atomic mean here?**

Atomic means that an operation appears to happen as one indivisible change to observers.

For file replacement:

- Before rename: The original filename points to the old file.
    
- After rename: The original filename points to the new file.
    

You don't expose a partially written file under the original filename.

There is an important nuance: atomic rename is not identical to guaranteed durability after sudden power loss.

For stronger crash durability, a robust implementation should:

1. Write the temporary file completely.
    
2. Call `fsync()` on the temporary file.
    
3. Close it and check errors.
    
4. Rename it over the original.
    
5. Call `fsync()` on the parent directory to persist the directory entry update.
    

You should also consider:

- Preserving original file permissions and ownership where appropriate.
    
- Creating the temporary file in the same directory/filesystem.
    
- Cleaning up temporary files on failure.
    
- Handling symbolic links and special files correctly.
    

## **5. Is atomic saving always better?**

It is generally safer against partial writes, but it has trade-offs.

For example, replacing a file through rename can change its inode.

That matters if:

- Another process has the original file open.
    
- The original file had special permissions or metadata.
    
- The filename is a symbolic link.
    
- Other programs rely on the original file identity.
    

So a production-quality editor needs to handle these cases deliberately.

### **Interview takeaway**

Kilo currently truncates and rewrites the original file. This is simple but risky because a write failure after truncation can destroy the previous content. I would improve it using a temporary file, write the complete content, synchronize it, and atomically rename it over the original.

# **Final revision: All 8 questions at a glance**

These are the core concepts you should remember before your evaluation.

|Question|Main concept|Key technical terms|
|---|---|---|
|Q1. Why not ncurses?|Understanding terminal internals|`termios`, VT100, ANSI|
|Q2. Ctrl+C and crashes|Terminal restoration and signals|`ISIG`, `atexit()`, `SIGKILL`, `SIGSEGV`|
|Q3. OPOST and IXON|Input/output processing|`IXON`, `OPOST`, `ONLCR`|
|Q4. chars and render|Data vs presentation|`erow`, `render`, tab expansion|
|Q5. Append buffer|Efficient screen rendering|`abuf`, `realloc`, `write()`|
|Q6. Terminal resizing|Signal handling and dimensions|`SIGWINCH`, `ioctl()`, `TIOCGWINSZ`|
|Q7. Row array limitations|Data structure trade-offs|Dynamic arrays, gap buffers, ropes|
|Q8. Safer saving|File reliability|`ftruncate()`, `fsync()`, `rename()`|

## **My suggestion: Prepare for these five follow-up questions**

These are particularly useful because they test whether you understand the concepts beyond memorized answers.

**Advanced interview practice**

0/5

**1****.** **If one write() is not atomic, why is abuf still useful?**

Reveal answer

**2****.** **Why can't atexit() restore the terminal after SIGKILL?**

Reveal answer

**3****.** **Why is a gap buffer better for editing near the cursor?**

Reveal answer

**4****.** **Why is rename() safer than ftruncate() followed by write()?**

Reveal answer

**5****.** **Why does syntax highlighting need to reprocess subsequent rows?**

Reveal answer

**One final piece of advice:** In your evaluation, distinguish between what Kilo currently implements and what you propose to implement. For planned features, explain the architecture and trade-offs confidently, but don't claim implementation or testing that hasn't happened. That honesty combined with a good technical explanation is much stronger than memorizing impressive terminology.