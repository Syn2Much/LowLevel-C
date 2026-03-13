# WinAPI Console I/O Reference

```
#include <windows.h>
```

---

## Console Allocation

### AllocConsole / FreeConsole / AttachConsole

```c
BOOL AllocConsole(void);     // allocate a new console for this process
BOOL FreeConsole(void);      // detach from current console
BOOL AttachConsole(DWORD dwProcessId); // attach to another process's console
```

| dwProcessId | Meaning |
|-------------|---------|
| PID | Attach to that process's console |
| `ATTACH_PARENT_PROCESS` (`(DWORD)-1`) | Attach to parent's console |

A process can have at most one console. `AllocConsole` fails if one is already attached. `FreeConsole` first if you need to switch.

```c
// GUI app that wants console output
AllocConsole();

// Or attach to parent (useful for CLI-launched GUI apps)
if (!AttachConsole(ATTACH_PARENT_PROCESS)) {
    AllocConsole();
}
```

**Gotcha**: Console subsystem apps (`/SUBSYSTEM:CONSOLE`) get a console automatically. Window subsystem apps (`/SUBSYSTEM:WINDOWS`) do not.

---

## Standard Handles

```c
HANDLE GetStdHandle(DWORD nStdHandle);
BOOL   SetStdHandle(DWORD nStdHandle, HANDLE hHandle);
```

| nStdHandle | Value | Default |
|------------|-------|---------|
| `STD_INPUT_HANDLE` | `(DWORD)-10` | Console input buffer |
| `STD_OUTPUT_HANDLE` | `(DWORD)-11` | Console screen buffer |
| `STD_ERROR_HANDLE` | `(DWORD)-12` | Console screen buffer |

Returns `INVALID_HANDLE_VALUE` on error or `NULL` if the handle has been redirected to nothing.

```c
HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
HANDLE hIn  = GetStdHandle(STD_INPUT_HANDLE);
HANDLE hErr = GetStdHandle(STD_ERROR_HANDLE);
```

**Gotcha**: `GetStdHandle` doesn't create or open anything. It returns whatever handle is set. If stdout is redirected to a file (via `>` or `CreateProcess` with redirected handles), you get a file handle, not a console handle. Use `GetConsoleMode` to check if a handle is actually a console.

```c
DWORD mode;
BOOL is_console = GetConsoleMode(hOut, &mode);
```

---

## ReadConsoleA / WriteConsoleA

```c
BOOL ReadConsoleA(
    HANDLE  hConsoleInput,
    LPVOID  lpBuffer,
    DWORD   nNumberOfCharsToRead,
    LPDWORD lpNumberOfCharsRead,
    LPVOID  pInputControl          // NULL usually, or CONSOLE_READCONSOLE_CONTROL*
);

BOOL WriteConsoleA(
    HANDLE  hConsoleOutput,
    const VOID *lpBuffer,
    DWORD   nNumberOfCharsToWrite,
    LPDWORD lpNumberOfCharsWritten,
    LPVOID  lpReserved             // must be NULL
);
```

```c
// Write to console
HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
const char *msg = "Enter command: ";
DWORD written;
WriteConsoleA(hOut, msg, (DWORD)strlen(msg), &written, NULL);

// Read line from console
HANDLE hIn = GetStdHandle(STD_INPUT_HANDLE);
char buf[256];
DWORD charsRead;
ReadConsoleA(hIn, buf, sizeof(buf) - 1, &charsRead, NULL);
buf[charsRead] = '\0';
// buf includes \r\n at the end
```

**Gotcha**: `WriteConsoleA`/`ReadConsoleA` only work on actual console handles. If stdout is redirected to a file, they fail. Use `WriteFile`/`ReadFile` for handles that might be redirected. This is what the C runtime does internally.

**Gotcha**: `ReadConsoleA` includes the trailing `\r\n` in the buffer. Strip it:
```c
if (charsRead >= 2 && buf[charsRead - 2] == '\r') {
    buf[charsRead - 2] = '\0';
}
```

---

## Console Title

```c
BOOL  SetConsoleTitleA(LPCSTR lpConsoleTitle);
DWORD GetConsoleTitleA(LPSTR lpConsoleTitle, DWORD nSize);
```

```c
SetConsoleTitleA("C2 Control Panel");

char title[MAX_PATH];
GetConsoleTitleA(title, MAX_PATH);
```

---

## Console Screen Buffer Info

```c
typedef struct _CONSOLE_SCREEN_BUFFER_INFO {
    COORD      dwSize;              // buffer width/height (columns x rows)
    COORD      dwCursorPosition;    // current cursor position
    WORD       wAttributes;         // current text attributes (color)
    SMALL_RECT srWindow;            // visible window region
    COORD      dwMaximumWindowSize;
} CONSOLE_SCREEN_BUFFER_INFO;

BOOL GetConsoleScreenBufferInfo(HANDLE hConsoleOutput, PCONSOLE_SCREEN_BUFFER_INFO lpConsoleScreenBufferInfo);
```

```c
CONSOLE_SCREEN_BUFFER_INFO csbi;
GetConsoleScreenBufferInfo(hOut, &csbi);

int columns = csbi.dwSize.X;
int rows = csbi.dwSize.Y;
int visible_rows = csbi.srWindow.Bottom - csbi.srWindow.Top + 1;
int cursor_x = csbi.dwCursorPosition.X;
int cursor_y = csbi.dwCursorPosition.Y;
```

### SetConsoleCursorPosition

```c
BOOL SetConsoleCursorPosition(HANDLE hConsoleOutput, COORD dwCursorPosition);
```

```c
COORD pos = { 0, 0 }; // top-left
SetConsoleCursorPosition(hOut, pos);

// Move to column 10, row 5
COORD pos2 = { 10, 5 };
SetConsoleCursorPosition(hOut, pos2);
```

---

## Console Colors — SetConsoleTextAttribute

```c
BOOL SetConsoleTextAttribute(HANDLE hConsoleOutput, WORD wAttributes);
```

### Foreground Colors (text)

| Constant | Value | Color |
|----------|-------|-------|
| `FOREGROUND_BLUE` | `0x0001` | Blue |
| `FOREGROUND_GREEN` | `0x0002` | Green |
| `FOREGROUND_RED` | `0x0004` | Red |
| `FOREGROUND_INTENSITY` | `0x0008` | Bright/bold |

### Background Colors

| Constant | Value | Color |
|----------|-------|-------|
| `BACKGROUND_BLUE` | `0x0010` | Blue |
| `BACKGROUND_GREEN` | `0x0020` | Green |
| `BACKGROUND_RED` | `0x0040` | Red |
| `BACKGROUND_INTENSITY` | `0x0080` | Bright |

### Common Color Combinations

| Expression | Result |
|-----------|--------|
| `FOREGROUND_RED \| FOREGROUND_INTENSITY` | Bright red text |
| `FOREGROUND_RED \| FOREGROUND_GREEN` | Yellow text |
| `FOREGROUND_RED \| FOREGROUND_GREEN \| FOREGROUND_BLUE` | White text |
| `FOREGROUND_GREEN \| FOREGROUND_INTENSITY` | Bright green text |
| `FOREGROUND_BLUE \| FOREGROUND_INTENSITY` | Bright blue text |
| `FOREGROUND_RED \| FOREGROUND_BLUE` | Magenta text |
| `FOREGROUND_GREEN \| FOREGROUND_BLUE` | Cyan text |
| `0` | Black text |
| `FOREGROUND_RED \| BACKGROUND_RED \| BACKGROUND_GREEN \| BACKGROUND_BLUE` | Red on white |
| `FOREGROUND_RED \| FOREGROUND_INTENSITY \| BACKGROUND_BLUE` | Bright red on blue |

### Additional Attributes

| Constant | Value | Effect |
|----------|-------|--------|
| `COMMON_LVB_REVERSE_VIDEO` | `0x4000` | Swap foreground/background |
| `COMMON_LVB_UNDERSCORE` | `0x8000` | Underline (not all terminals) |

```c
HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);

// Save current attributes
CONSOLE_SCREEN_BUFFER_INFO csbi;
GetConsoleScreenBufferInfo(hOut, &csbi);
WORD originalAttrs = csbi.wAttributes;

// Red text
SetConsoleTextAttribute(hOut, FOREGROUND_RED | FOREGROUND_INTENSITY);
printf("[ERROR] Something broke\n");

// Green text
SetConsoleTextAttribute(hOut, FOREGROUND_GREEN | FOREGROUND_INTENSITY);
printf("[OK] All good\n");

// Yellow text on blue background
SetConsoleTextAttribute(hOut, FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_INTENSITY | BACKGROUND_BLUE);
printf("[WARN] Watch out\n");

// Restore original
SetConsoleTextAttribute(hOut, originalAttrs);
```

---

## Console Mode

```c
BOOL GetConsoleMode(HANDLE hConsole, LPDWORD lpMode);
BOOL SetConsoleMode(HANDLE hConsole, DWORD dwMode);
```

### Input Mode Flags (STD_INPUT_HANDLE)

| Flag | Value | Notes |
|------|-------|-------|
| `ENABLE_PROCESSED_INPUT` | `0x0001` | Ctrl+C generates signal instead of being read as input |
| `ENABLE_LINE_INPUT` | `0x0002` | ReadConsole waits for Enter. Without this, returns immediately. |
| `ENABLE_ECHO_INPUT` | `0x0004` | Echo typed chars. Requires `ENABLE_LINE_INPUT`. |
| `ENABLE_WINDOW_INPUT` | `0x0008` | Include window resize events in input buffer |
| `ENABLE_MOUSE_INPUT` | `0x0010` | Include mouse events |
| `ENABLE_INSERT_MODE` | `0x0020` | Insert mode for line editing |
| `ENABLE_QUICK_EDIT_MODE` | `0x0040` | Mouse selects text (right-click to paste) |
| `ENABLE_EXTENDED_FLAGS` | `0x0080` | Required to set `ENABLE_QUICK_EDIT_MODE` or `ENABLE_INSERT_MODE` |
| `ENABLE_VIRTUAL_TERMINAL_INPUT` | `0x0200` | Translate input to VT sequences |

### Output Mode Flags (STD_OUTPUT_HANDLE)

| Flag | Value | Notes |
|------|-------|-------|
| `ENABLE_PROCESSED_OUTPUT` | `0x0001` | Process `\b`, `\t`, `\n`, `\r`, `\a` |
| `ENABLE_WRAP_AT_EOL_OUTPUT` | `0x0002` | Cursor wraps at end of line |
| `ENABLE_VIRTUAL_TERMINAL_PROCESSING` | `0x0004` | Process ANSI/VT100 escape sequences. Win10+. |
| `DISABLE_NEWLINE_AUTO_RETURN` | `0x0008` | Don't auto-CR on LF (use with VT processing) |
| `ENABLE_LVB_GRID_WORLDWIDE` | `0x0010` | Allow all Unicode characters to be displayed |

### Raw Input (no line buffering, no echo)

```c
HANDLE hIn = GetStdHandle(STD_INPUT_HANDLE);
DWORD origMode;
GetConsoleMode(hIn, &origMode);

// Disable line input and echo — read char by char
SetConsoleMode(hIn, origMode & ~(ENABLE_LINE_INPUT | ENABLE_ECHO_INPUT));

char ch;
DWORD read;
ReadConsoleA(hIn, &ch, 1, &read, NULL);
// ch has the character immediately, no Enter needed

// Restore
SetConsoleMode(hIn, origMode);
```

### Password Input (no echo)

```c
HANDLE hIn = GetStdHandle(STD_INPUT_HANDLE);
DWORD origMode;
GetConsoleMode(hIn, &origMode);

SetConsoleMode(hIn, origMode & ~ENABLE_ECHO_INPUT);

char password[128];
DWORD read;
printf("Password: ");
ReadConsoleA(hIn, password, sizeof(password) - 1, &read, NULL);
password[read] = '\0';
// strip \r\n
if (read >= 2 && password[read - 2] == '\r') password[read - 2] = '\0';
printf("\n");

SetConsoleMode(hIn, origMode);
```

---

## ANSI / Virtual Terminal Processing (Windows 10+)

### Enable VT Processing

```c
HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
DWORD mode;
GetConsoleMode(hOut, &mode);
SetConsoleMode(hOut, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING);

// Now ANSI escape codes work
printf("\033[31mRed text\033[0m\n");
printf("\033[1;32mBold green\033[0m\n");
printf("\033[2J\033[H"); // clear screen and move to top-left
```

### Common ANSI Escape Sequences

| Sequence | Effect |
|----------|--------|
| `\033[0m` | Reset all attributes |
| `\033[1m` | Bold / bright |
| `\033[2m` | Dim |
| `\033[4m` | Underline |
| `\033[7m` | Reverse video |
| `\033[30m` - `\033[37m` | Foreground color (black, red, green, yellow, blue, magenta, cyan, white) |
| `\033[40m` - `\033[47m` | Background color |
| `\033[90m` - `\033[97m` | Bright foreground |
| `\033[100m` - `\033[107m` | Bright background |
| `\033[38;5;Nm` | 256-color foreground (N = 0-255) |
| `\033[48;5;Nm` | 256-color background |
| `\033[38;2;R;G;Bm` | RGB foreground (24-bit) |
| `\033[48;2;R;G;Bm` | RGB background (24-bit) |

**Cursor movement:**

| Sequence | Effect |
|----------|--------|
| `\033[H` | Move to (1,1) — top left |
| `\033[r;cH` | Move to row r, column c (1-based) |
| `\033[nA` | Move up n lines |
| `\033[nB` | Move down n lines |
| `\033[nC` | Move right n columns |
| `\033[nD` | Move left n columns |
| `\033[s` | Save cursor position |
| `\033[u` | Restore cursor position |

**Clearing:**

| Sequence | Effect |
|----------|--------|
| `\033[2J` | Clear entire screen |
| `\033[0J` | Clear from cursor to end of screen |
| `\033[1J` | Clear from start of screen to cursor |
| `\033[2K` | Clear entire line |
| `\033[0K` | Clear from cursor to end of line |
| `\033[1K` | Clear from start of line to cursor |

**Gotcha**: VT processing is per-handle. If you need it on both stdout and stderr, enable it on both.

**Gotcha**: `ENABLE_VIRTUAL_TERMINAL_PROCESSING` is only available on Windows 10 version 1511+. On older systems, `SetConsoleMode` will fail. Check the return value and fall back to `SetConsoleTextAttribute`.

```c
// Graceful fallback
HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
DWORD mode;
GetConsoleMode(hOut, &mode);
BOOL vt_supported = SetConsoleMode(hOut, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING);

if (vt_supported) {
    printf("\033[31mRed via ANSI\033[0m\n");
} else {
    SetConsoleTextAttribute(hOut, FOREGROUND_RED | FOREGROUND_INTENSITY);
    printf("Red via legacy API\n");
    SetConsoleTextAttribute(hOut, 7); // default gray
}
```

### Enable VT Input

For reading arrow keys, function keys, etc. as VT sequences instead of `INPUT_RECORD` events:

```c
HANDLE hIn = GetStdHandle(STD_INPUT_HANDLE);
DWORD mode;
GetConsoleMode(hIn, &mode);
SetConsoleMode(hIn, mode | ENABLE_VIRTUAL_TERMINAL_INPUT);
```

---

## Console Control Handlers

```c
typedef BOOL (WINAPI *PHANDLER_ROUTINE)(DWORD dwCtrlType);

BOOL SetConsoleCtrlHandler(PHANDLER_ROUTINE HandlerRoutine, BOOL Add);
```

### Control Event Types

| Constant | Value | Trigger |
|----------|-------|---------|
| `CTRL_C_EVENT` | `0` | Ctrl+C |
| `CTRL_BREAK_EVENT` | `1` | Ctrl+Break |
| `CTRL_CLOSE_EVENT` | `2` | Console window close button |
| `CTRL_LOGOFF_EVENT` | `5` | User logoff (services only) |
| `CTRL_SHUTDOWN_EVENT` | `6` | System shutdown (services only) |

```c
volatile BOOL g_running = TRUE;

BOOL WINAPI ctrl_handler(DWORD dwCtrlType) {
    switch (dwCtrlType) {
    case CTRL_C_EVENT:
    case CTRL_BREAK_EVENT:
        printf("\nCaught Ctrl+C/Break, shutting down...\n");
        g_running = FALSE;
        return TRUE;  // handled, don't terminate
    case CTRL_CLOSE_EVENT:
        printf("\nConsole closing...\n");
        g_running = FALSE;
        return TRUE;
    default:
        return FALSE; // not handled, let default handler run
    }
}

int main(void) {
    SetConsoleCtrlHandler(ctrl_handler, TRUE);  // TRUE = add

    while (g_running) {
        // main loop
        Sleep(100);
    }

    // cleanup here

    SetConsoleCtrlHandler(ctrl_handler, FALSE); // FALSE = remove
    return 0;
}
```

**Gotcha**: `CTRL_CLOSE_EVENT` handler has ~5 seconds to complete before Windows force-terminates the process. Do your cleanup fast.

**Gotcha**: The handler runs on a separate thread, not the main thread. Use proper synchronization for shared state. `volatile` alone isn't enough for complex data — use `InterlockedExchange` or similar.

**Gotcha**: Returning `TRUE` prevents the default handler (which calls `ExitProcess`). Returning `FALSE` passes it to the next handler in the chain.

### Ignore Ctrl+C

```c
SetConsoleCtrlHandler(NULL, TRUE); // ignore Ctrl+C entirely
```

### Generate Ctrl+C to Another Process

```c
// Send CTRL_C_EVENT to a process group
GenerateConsoleCtrlEvent(CTRL_C_EVENT, 0); // 0 = all processes sharing this console

// Send to specific process group (set via CREATE_NEW_PROCESS_GROUP in CreateProcess)
GenerateConsoleCtrlEvent(CTRL_C_EVENT, targetProcessGroupId);
```

---

## Fill Console Output

### FillConsoleOutputCharacterA

```c
BOOL FillConsoleOutputCharacterA(
    HANDLE  hConsoleOutput,
    CHAR    cCharacter,
    DWORD   nLength,
    COORD   dwWriteCoord,
    LPDWORD lpNumberOfCharsWritten
);
```

### FillConsoleOutputAttribute

```c
BOOL FillConsoleOutputAttribute(
    HANDLE  hConsoleOutput,
    WORD    wAttribute,
    DWORD   nLength,
    COORD   dwWriteCoord,
    LPDWORD lpNumberOfAttrsWritten
);
```

### Clear Screen (without VT sequences)

```c
void clear_screen(void) {
    HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
    CONSOLE_SCREEN_BUFFER_INFO csbi;
    GetConsoleScreenBufferInfo(hOut, &csbi);

    DWORD cellCount = csbi.dwSize.X * csbi.dwSize.Y;
    COORD homeCoords = { 0, 0 };
    DWORD written;

    // Fill with spaces
    FillConsoleOutputCharacterA(hOut, ' ', cellCount, homeCoords, &written);

    // Reset attributes
    FillConsoleOutputAttribute(hOut, csbi.wAttributes, cellCount, homeCoords, &written);

    // Move cursor home
    SetConsoleCursorPosition(hOut, homeCoords);
}
```

### Clear Current Line

```c
void clear_line(void) {
    HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
    CONSOLE_SCREEN_BUFFER_INFO csbi;
    GetConsoleScreenBufferInfo(hOut, &csbi);

    COORD lineStart = { 0, csbi.dwCursorPosition.Y };
    DWORD written;
    FillConsoleOutputCharacterA(hOut, ' ', csbi.dwSize.X, lineStart, &written);
    FillConsoleOutputAttribute(hOut, csbi.wAttributes, csbi.dwSize.X, lineStart, &written);
    SetConsoleCursorPosition(hOut, lineStart);
}
```

---

## WriteConsoleOutputCharacterA / WriteConsoleOutputAttribute

Direct writes to specific positions without moving the cursor:

```c
BOOL WriteConsoleOutputCharacterA(
    HANDLE  hConsoleOutput,
    LPCSTR  lpCharacter,
    DWORD   nLength,
    COORD   dwWriteCoord,
    LPDWORD lpNumberOfCharsWritten
);

BOOL WriteConsoleOutputAttribute(
    HANDLE     hConsoleOutput,
    const WORD *lpAttribute,
    DWORD      nLength,
    COORD      dwWriteCoord,
    LPDWORD    lpNumberOfAttrsWritten
);
```

```c
// Write "STATUS: OK" at row 0, column 50 without moving cursor
HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
COORD pos = { 50, 0 };
DWORD written;
const char *status = "STATUS: OK";
WriteConsoleOutputCharacterA(hOut, status, (DWORD)strlen(status), pos, &written);

// Set those characters to green
WORD attrs[10];
for (int i = 0; i < 10; i++) attrs[i] = FOREGROUND_GREEN | FOREGROUND_INTENSITY;
WriteConsoleOutputAttribute(hOut, attrs, 10, pos, &written);
```

---

## Console Input Records

For reading key events, mouse events, window resize events:

```c
BOOL ReadConsoleInputA(
    HANDLE        hConsoleInput,
    PINPUT_RECORD lpBuffer,
    DWORD         nLength,
    LPDWORD       lpNumberOfEventsRead
);

BOOL PeekConsoleInputA(
    HANDLE        hConsoleInput,
    PINPUT_RECORD lpBuffer,
    DWORD         nLength,
    LPDWORD       lpNumberOfEventsRead
);

BOOL GetNumberOfConsoleInputEvents(
    HANDLE  hConsoleInput,
    LPDWORD lpcNumberOfEvents
);
```

```c
typedef struct _INPUT_RECORD {
    WORD  EventType;
    union {
        KEY_EVENT_RECORD          KeyEvent;
        MOUSE_EVENT_RECORD        MouseEvent;
        WINDOW_BUFFER_SIZE_RECORD WindowBufferSizeEvent;
        MENU_EVENT_RECORD         MenuEvent;
        FOCUS_EVENT_RECORD        FocusEvent;
    } Event;
} INPUT_RECORD;

typedef struct _KEY_EVENT_RECORD {
    BOOL  bKeyDown;
    WORD  wRepeatCount;
    WORD  wVirtualKeyCode;
    WORD  wVirtualScanCode;
    union {
        WCHAR UnicodeChar;
        CHAR  AsciiChar;
    } uChar;
    DWORD dwControlKeyState;
} KEY_EVENT_RECORD;
```

| EventType | Value | Meaning |
|-----------|-------|---------|
| `KEY_EVENT` | `0x0001` | Keyboard |
| `MOUSE_EVENT` | `0x0002` | Mouse |
| `WINDOW_BUFFER_SIZE_EVENT` | `0x0004` | Console resize |
| `MENU_EVENT` | `0x0008` | (internal, ignore) |
| `FOCUS_EVENT` | `0x0010` | (internal, ignore) |

```c
// Non-blocking keypress check
HANDLE hIn = GetStdHandle(STD_INPUT_HANDLE);
INPUT_RECORD ir;
DWORD events;

while (1) {
    DWORD numEvents;
    GetNumberOfConsoleInputEvents(hIn, &numEvents);
    if (numEvents == 0) {
        Sleep(10);
        continue;
    }

    ReadConsoleInputA(hIn, &ir, 1, &events);
    if (ir.EventType == KEY_EVENT && ir.Event.KeyEvent.bKeyDown) {
        char ch = ir.Event.KeyEvent.uChar.AsciiChar;
        WORD vk = ir.Event.KeyEvent.wVirtualKeyCode;

        if (vk == VK_ESCAPE) break;
        if (ch) printf("Key: '%c' (0x%02X)\n", ch, ch);
        else printf("VK: 0x%04X\n", vk);
    }
}
```

### Control Key State Flags

| Flag | Value | Notes |
|------|-------|-------|
| `CAPSLOCK_ON` | `0x0080` | Caps Lock active |
| `ENHANCED_KEY` | `0x0100` | Extended key (arrows, numpad, etc.) |
| `LEFT_ALT_PRESSED` | `0x0002` | Left Alt held |
| `LEFT_CTRL_PRESSED` | `0x0008` | Left Ctrl held |
| `NUMLOCK_ON` | `0x0020` | Num Lock active |
| `RIGHT_ALT_PRESSED` | `0x0001` | Right Alt held |
| `RIGHT_CTRL_PRESSED` | `0x0004` | Right Ctrl held |
| `SCROLLLOCK_ON` | `0x0040` | Scroll Lock active |
| `SHIFT_PRESSED` | `0x0010` | Shift held |

---

## freopen Pattern for GUI Apps

When a `SUBSYSTEM:WINDOWS` app needs console output (e.g., debug builds):

```c
#include <windows.h>
#include <stdio.h>

void attach_console(void) {
    if (!AttachConsole(ATTACH_PARENT_PROCESS)) {
        AllocConsole();
    }

    // Redirect C runtime streams to the console
    FILE *fp;
    freopen_s(&fp, "CONOUT$", "w", stdout);
    freopen_s(&fp, "CONOUT$", "w", stderr);
    freopen_s(&fp, "CONIN$",  "r", stdin);

    // Now printf/scanf work
    printf("Console attached.\n");
}

// Alternative without freopen (using raw handles)
void attach_console_raw(void) {
    AllocConsole();
    HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
    HANDLE hIn  = GetStdHandle(STD_INPUT_HANDLE);

    // Use WriteConsoleA/ReadConsoleA directly with these handles
    const char *msg = "Raw console output\n";
    DWORD written;
    WriteConsoleA(hOut, msg, (DWORD)strlen(msg), &written, NULL);
}
```

**Gotcha**: `freopen_s` with `"CONOUT$"` / `"CONIN$"` are Windows special device names that always refer to the attached console, regardless of redirection.

**Gotcha**: After `freopen`, you need `setvbuf(stdout, NULL, _IONBF, 0)` if you want unbuffered output (e.g., for real-time logging).

```c
freopen_s(&fp, "CONOUT$", "w", stdout);
setvbuf(stdout, NULL, _IONBF, 0); // no buffering
```

---

## Console Cursor Visibility

```c
typedef struct _CONSOLE_CURSOR_INFO {
    DWORD dwSize;    // 1-100, percentage of character cell filled
    BOOL  bVisible;
} CONSOLE_CURSOR_INFO;

BOOL GetConsoleCursorInfo(HANDLE hConsoleOutput, PCONSOLE_CURSOR_INFO lpConsoleCursorInfo);
BOOL SetConsoleCursorInfo(HANDLE hConsoleOutput, const CONSOLE_CURSOR_INFO *lpConsoleCursorInfo);
```

```c
// Hide cursor (useful for custom UI)
CONSOLE_CURSOR_INFO cci;
GetConsoleCursorInfo(hOut, &cci);
cci.bVisible = FALSE;
SetConsoleCursorInfo(hOut, &cci);

// Show cursor
cci.bVisible = TRUE;
SetConsoleCursorInfo(hOut, &cci);
```

---

## Console Screen Buffer

```c
// Create a new screen buffer
HANDLE hBuf = CreateConsoleScreenBuffer(
    GENERIC_READ | GENERIC_WRITE,
    FILE_SHARE_READ | FILE_SHARE_WRITE,
    NULL,
    CONSOLE_TEXTMODE_BUFFER,
    NULL
);

// Switch to it (double-buffering technique)
SetConsoleActiveScreenBuffer(hBuf);

// Write to it
DWORD written;
COORD pos = { 0, 0 };
const char *text = "Frame buffer content";
WriteConsoleOutputCharacterA(hBuf, text, (DWORD)strlen(text), pos, &written);

// Switch back to original
HANDLE hOriginal = GetStdHandle(STD_OUTPUT_HANDLE);
SetConsoleActiveScreenBuffer(hOriginal);

CloseHandle(hBuf);
```

Double-buffering pattern for flicker-free rendering:

```c
HANDLE buffers[2];
int current = 0;
for (int i = 0; i < 2; i++) {
    buffers[i] = CreateConsoleScreenBuffer(
        GENERIC_READ | GENERIC_WRITE,
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        NULL, CONSOLE_TEXTMODE_BUFFER, NULL
    );
}

// Render loop
while (running) {
    HANDLE back = buffers[current];
    // ... draw to back buffer ...

    SetConsoleActiveScreenBuffer(back);
    current ^= 1;
    Sleep(16); // ~60fps
}
```

---

## SetConsoleOutputCP / SetConsoleCP

```c
BOOL SetConsoleOutputCP(UINT wCodePageID); // output encoding
BOOL SetConsoleCP(UINT wCodePageID);       // input encoding
UINT GetConsoleOutputCP(void);
UINT GetConsoleCP(void);
```

| Code Page | Constant | Encoding |
|-----------|----------|----------|
| 437 | - | OEM (original IBM PC) |
| 850 | - | OEM Multilingual Latin 1 |
| 1252 | - | Windows Latin 1 |
| 65001 | `CP_UTF8` | UTF-8 |

```c
// Enable UTF-8 output
SetConsoleOutputCP(CP_UTF8);
SetConsoleCP(CP_UTF8);
printf("Unicode works: \xE2\x9C\x93\n"); // checkmark
```

**Gotcha**: UTF-8 console output requires a font that supports the characters (Consolas, Cascadia Code, etc.). The default raster font won't work. Use `SetCurrentConsoleFontEx` or just tell the user to change their font.

---

## Console Window Size

```c
// Set window size (must not exceed buffer size)
SMALL_RECT rect = { 0, 0, 79, 24 }; // 80x25
SetConsoleWindowInfo(hOut, TRUE, &rect);

// Set buffer size
COORD bufSize = { 80, 25 };
SetConsoleScreenBufferSize(hOut, bufSize);
```

**Gotcha**: Order matters. If shrinking, set the window size first, then the buffer. If growing, set the buffer first, then the window. Otherwise `SetConsoleScreenBufferSize` fails because the window would extend beyond the buffer.

---

## Common Patterns

### Progress Bar

```c
void print_progress(int percent) {
    HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
    CONSOLE_SCREEN_BUFFER_INFO csbi;
    GetConsoleScreenBufferInfo(hOut, &csbi);

    COORD start = { 0, csbi.dwCursorPosition.Y };
    SetConsoleCursorPosition(hOut, start);

    printf("[");
    int width = 50;
    int filled = width * percent / 100;
    for (int i = 0; i < width; i++) {
        putchar(i < filled ? '#' : '.');
    }
    printf("] %3d%%", percent);
    fflush(stdout);
}
```

### Colored Output Helper

```c
void cprintf(WORD color, const char *fmt, ...) {
    HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
    CONSOLE_SCREEN_BUFFER_INFO csbi;
    GetConsoleScreenBufferInfo(hOut, &csbi);

    SetConsoleTextAttribute(hOut, color);

    va_list args;
    va_start(args, fmt);
    vprintf(fmt, args);
    va_end(args);

    SetConsoleTextAttribute(hOut, csbi.wAttributes);
}

// Usage
cprintf(FOREGROUND_RED | FOREGROUND_INTENSITY, "[!] Error: %s\n", msg);
cprintf(FOREGROUND_GREEN | FOREGROUND_INTENSITY, "[+] Done\n");
```

---

## Common Error Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 5 | `ERROR_ACCESS_DENIED` | Handle doesn't have required access |
| 6 | `ERROR_INVALID_HANDLE` | Not a valid console handle (probably redirected) |
| 87 | `ERROR_INVALID_PARAMETER` | Bad flag or argument |

**Debug tip**: If console API calls fail silently, check if stdout is redirected. `GetFileType(GetStdHandle(STD_OUTPUT_HANDLE))` returns `FILE_TYPE_CHAR` for a real console, `FILE_TYPE_DISK` for file redirection, `FILE_TYPE_PIPE` for pipe redirection.
