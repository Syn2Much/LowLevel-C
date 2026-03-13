# WinAPI Window Management Reference

```c
#include <windows.h>
```

Link with `-luser32`.

---

## Finding Windows

### FindWindowA

```c
HWND FindWindowA(
    LPCSTR lpClassName,   // window class name, or NULL
    LPCSTR lpWindowName   // window title, or NULL
);
```

Returns `NULL` if not found. Searches only top-level windows.

```c
HWND hwnd = FindWindowA("Notepad", NULL);           // by class name
HWND hwnd2 = FindWindowA(NULL, "Untitled - Notepad"); // by title
HWND hwnd3 = FindWindowA("Notepad", "myfile.txt - Notepad"); // both
```

### FindWindowExA

```c
HWND FindWindowExA(
    HWND   hWndParent,    // parent window, or NULL for desktop children
    HWND   hWndChildAfter,// search after this child, or NULL from start
    LPCSTR lpszClass,     // class name, or NULL
    LPCSTR lpszWindow     // title, or NULL
);
```

```c
// Find the Edit control inside Notepad
HWND notepad = FindWindowA("Notepad", NULL);
HWND edit = FindWindowExA(notepad, NULL, "Edit", NULL);
```

---

## Enumerating Windows

### EnumWindows

```c
BOOL EnumWindows(
    WNDENUMPROC lpEnumFunc,  // callback
    LPARAM      lParam       // user data passed to callback
);
```

Callback signature:
```c
BOOL CALLBACK EnumWindowsProc(HWND hwnd, LPARAM lParam);
// return TRUE to continue, FALSE to stop
```

```c
BOOL CALLBACK enum_callback(HWND hwnd, LPARAM lparam) {
    char title[256];
    char classname[256];

    if (!IsWindowVisible(hwnd)) return TRUE;  // skip invisible

    GetWindowTextA(hwnd, title, sizeof(title));
    GetClassNameA(hwnd, classname, sizeof(classname));

    if (title[0] != '\0') {
        DWORD pid;
        GetWindowThreadProcessId(hwnd, &pid);
        printf("HWND=0x%p PID=%lu class=\"%s\" title=\"%s\"\n",
            (void *)hwnd, pid, classname, title);
    }
    return TRUE;
}

int main(void) {
    EnumWindows(enum_callback, 0);
    return 0;
}
```

### EnumChildWindows

```c
BOOL EnumChildWindows(
    HWND        hWndParent,
    WNDENUMPROC lpEnumFunc,
    LPARAM      lParam
);
```

Enumerates all child windows (and their descendants) recursively.

```c
BOOL CALLBACK child_callback(HWND hwnd, LPARAM lparam) {
    char classname[256];
    GetClassNameA(hwnd, classname, sizeof(classname));
    printf("  Child: 0x%p class=\"%s\"\n", (void *)hwnd, classname);
    return TRUE;
}

// enumerate children of notepad
HWND parent = FindWindowA("Notepad", NULL);
EnumChildWindows(parent, child_callback, 0);
```

---

## Window Properties

### GetWindowTextA / SetWindowTextA

```c
char title[256];
GetWindowTextA(hwnd, title, sizeof(title));
// returns length in chars (0 if empty or error)

SetWindowTextA(hwnd, "New Title");
```

**Gotcha**: `GetWindowTextA` for windows in other processes uses `WM_GETTEXT` internally. It can hang if the target window's message loop is blocked. Use `SendMessageTimeoutA` with `WM_GETTEXT` if you need a timeout.

### GetWindowThreadProcessId

```c
DWORD pid;
DWORD tid = GetWindowThreadProcessId(hwnd, &pid);
printf("PID: %lu, TID: %lu\n", pid, tid);
```

### GetClassName

```c
char classname[256];
GetClassNameA(hwnd, classname, sizeof(classname));
```

### IsWindowVisible / IsWindow / IsWindowEnabled

```c
if (IsWindow(hwnd))         printf("Valid window handle\n");
if (IsWindowVisible(hwnd))  printf("Window is visible\n");
if (IsWindowEnabled(hwnd))  printf("Window is enabled\n");
```

### GetForegroundWindow / SetForegroundWindow

```c
HWND fg = GetForegroundWindow();

// SetForegroundWindow has restrictions — your process must own the foreground
// or use AllowSetForegroundWindow / AttachThreadInput tricks
SetForegroundWindow(hwnd);
```

**Gotcha**: Since Windows 98/2000, a background process cannot steal focus. `SetForegroundWindow` from a background process will flash the taskbar button instead. Workarounds:
- Call `AllowSetForegroundWindow(pid)` from the foreground process
- Use `AttachThreadInput` to attach to the foreground thread before calling
- `SystemParametersInfo(SPI_SETFOREGROUNDLOCKTIMEOUT, 0, NULL, 0)` — persistent, affects all apps

### GetDesktopWindow

```c
HWND desktop = GetDesktopWindow();
// the root of the window hierarchy
```

---

## Window Manipulation

### ShowWindow

```c
ShowWindow(hwnd, SW_SHOW);
```

| Constant           | Value | Description                                      |
|--------------------|-------|--------------------------------------------------|
| `SW_HIDE`          | `0`   | Hide the window.                                 |
| `SW_SHOWNORMAL`    | `1`   | Activate and restore to normal.                  |
| `SW_SHOWMINIMIZED` | `2`   | Activate and minimize.                           |
| `SW_SHOWMAXIMIZED` | `3`   | Activate and maximize.                           |
| `SW_SHOWNOACTIVATE`| `4`   | Show at most recent size/position, no activate.  |
| `SW_SHOW`          | `5`   | Activate at current size/position.               |
| `SW_MINIMIZE`      | `6`   | Minimize, activate next.                         |
| `SW_SHOWMINNOACTIVE`| `7`  | Minimize, no activate.                           |
| `SW_SHOWNA`        | `8`   | Show current state, no activate.                 |
| `SW_RESTORE`       | `9`   | Activate and restore (from min/max).             |
| `SW_SHOWDEFAULT`   | `10`  | Based on STARTUPINFO.                            |
| `SW_FORCEMINIMIZE` | `11`  | Minimize even if hung.                           |

### SetWindowPos

```c
BOOL SetWindowPos(
    HWND hWnd,
    HWND hWndInsertAfter,  // Z-order
    int  X, int Y,
    int  cx, int cy,       // width, height
    UINT uFlags
);
```

#### Z-Order Constants

| Constant           | Value         | Description                    |
|--------------------|---------------|--------------------------------|
| `HWND_TOP`         | `(HWND)0`     | Top of Z-order.               |
| `HWND_BOTTOM`      | `(HWND)1`     | Bottom of Z-order.            |
| `HWND_TOPMOST`     | `(HWND)-1`    | Above all non-topmost windows. Stays on top. |
| `HWND_NOTOPMOST`   | `(HWND)-2`    | Remove topmost flag.           |

#### SWP Flags

| Flag                  | Value    | Description                              |
|-----------------------|---------|------------------------------------------|
| `SWP_NOSIZE`         | `0x0001`| Ignore cx, cy.                           |
| `SWP_NOMOVE`         | `0x0002`| Ignore X, Y.                             |
| `SWP_NOZORDER`       | `0x0004`| Ignore hWndInsertAfter.                  |
| `SWP_NOACTIVATE`     | `0x0010`| Don't activate.                          |
| `SWP_SHOWWINDOW`     | `0x0040`| Show the window.                         |
| `SWP_HIDEWINDOW`     | `0x0080`| Hide the window.                         |
| `SWP_FRAMECHANGED`   | `0x0020`| Reapply frame styles (WM_NCCALCSIZE).   |
| `SWP_NOOWNERZORDER`  | `0x0200`| Don't change owner Z-order.              |
| `SWP_NOSENDCHANGING` | `0x0400`| Don't send WM_WINDOWPOSCHANGING.         |

```c
// make window always-on-top without moving or resizing
SetWindowPos(hwnd, HWND_TOPMOST, 0, 0, 0, 0,
    SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE);

// move and resize
SetWindowPos(hwnd, NULL, 100, 100, 800, 600, SWP_NOZORDER);
```

### MoveWindow

```c
MoveWindow(hwnd, 100, 100, 800, 600, TRUE);  // TRUE = repaint
```

### SetWindowLongPtrA — Modify Window Styles

```c
LONG_PTR SetWindowLongPtrA(HWND hWnd, int nIndex, LONG_PTR dwNewLong);
LONG_PTR GetWindowLongPtrA(HWND hWnd, int nIndex);
```

| Index          | Description                    |
|----------------|--------------------------------|
| `GWL_STYLE`   | Window style (WS_*).          |
| `GWL_EXSTYLE` | Extended style (WS_EX_*).     |
| `GWLP_WNDPROC`| Window procedure pointer.      |
| `GWLP_USERDATA`| User data pointer.            |

```c
// remove title bar and border (make borderless)
LONG_PTR style = GetWindowLongPtrA(hwnd, GWL_STYLE);
style &= ~(WS_CAPTION | WS_THICKFRAME | WS_SYSMENU);
SetWindowLongPtrA(hwnd, GWL_STYLE, style);
SetWindowPos(hwnd, NULL, 0, 0, 0, 0,
    SWP_NOMOVE | SWP_NOSIZE | SWP_NOZORDER | SWP_FRAMECHANGED);

// make window transparent (click-through)
LONG_PTR exstyle = GetWindowLongPtrA(hwnd, GWL_EXSTYLE);
exstyle |= WS_EX_LAYERED | WS_EX_TRANSPARENT;
SetWindowLongPtrA(hwnd, GWL_EXSTYLE, exstyle);
// set opacity (0 = invisible, 255 = opaque)
SetLayeredWindowAttributes(hwnd, 0, 128, LWA_ALPHA);
```

---

## Messages

### SendMessageA / PostMessageA

```c
// SendMessage — synchronous, blocks until target processes the message
LRESULT SendMessageA(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam);

// PostMessage — asynchronous, queues message and returns immediately
BOOL PostMessageA(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam);
```

```c
// close a window
SendMessageA(hwnd, WM_CLOSE, 0, 0);

// type text into an Edit control
SendMessageA(edit_hwnd, WM_SETTEXT, 0, (LPARAM)"Hello World");

// get text from an Edit control
char buf[256];
SendMessageA(edit_hwnd, WM_GETTEXT, sizeof(buf), (LPARAM)buf);
```

### SendMessageTimeoutA

```c
LRESULT result;
DWORD_PTR dwResult;
SendMessageTimeoutA(
    hwnd,
    WM_GETTEXT,
    sizeof(buf),
    (LPARAM)buf,
    SMTO_ABORTIFHUNG,   // flags: SMTO_NORMAL, SMTO_BLOCK, SMTO_ABORTIFHUNG
    1000,                // timeout in ms
    &dwResult
);
```

Use this when sending messages to windows in other processes to avoid hanging if the target is unresponsive.

### Common Messages

| Message         | wParam                    | lParam                   | Description                  |
|-----------------|---------------------------|--------------------------|------------------------------|
| `WM_CLOSE`      | 0                         | 0                        | Request window close.        |
| `WM_DESTROY`    | 0                         | 0                        | Window is being destroyed.   |
| `WM_COMMAND`    | control ID / menu ID      | control HWND             | Menu/control notification.   |
| `WM_KEYDOWN`    | virtual key code          | repeat/scan/flags        | Key pressed.                 |
| `WM_KEYUP`      | virtual key code          | repeat/scan/flags        | Key released.                |
| `WM_CHAR`       | character code            | repeat/scan/flags        | Translated character.        |
| `WM_SETTEXT`    | 0                         | (LPARAM)(LPCSTR)text     | Set window/control text.     |
| `WM_GETTEXT`    | buffer size               | (LPARAM)(LPSTR)buffer    | Get window/control text.     |
| `WM_COPYDATA`   | (WPARAM)sender HWND       | (LPARAM)COPYDATASTRUCT*  | IPC data transfer.           |

### WM_COPYDATA for IPC

```c
typedef struct tagCOPYDATASTRUCT {
    ULONG_PTR dwData;   // user-defined ID
    DWORD     cbData;   // data size in bytes
    PVOID     lpData;   // pointer to data
} COPYDATASTRUCT;
```

**Sender:**
```c
const char *msg = "hello from sender";
COPYDATASTRUCT cds;
cds.dwData = 1;                        // application-defined type
cds.cbData = (DWORD)(strlen(msg) + 1);
cds.lpData = (PVOID)msg;

HWND target = FindWindowA(NULL, "ReceiverWindow");
SendMessageA(target, WM_COPYDATA, (WPARAM)my_hwnd, (LPARAM)&cds);
```

**Receiver (in window proc):**
```c
case WM_COPYDATA: {
    COPYDATASTRUCT *cds = (COPYDATASTRUCT *)lParam;
    if (cds->dwData == 1) {
        printf("Received: %s\n", (char *)cds->lpData);
    }
    return TRUE;
}
```

**Gotcha**: `WM_COPYDATA` is synchronous. The data is only valid during message processing — copy it if you need it later. The OS marshals the data across process boundaries (unlike most messages where pointers are invalid cross-process).

---

## Simulating Input

### SendInput

The modern way to simulate keyboard and mouse input.

```c
UINT SendInput(
    UINT    cInputs,    // number of INPUT structures
    LPINPUT pInputs,    // array of INPUT
    int     cbSize      // sizeof(INPUT)
);
```

### INPUT Structure

```c
typedef struct tagINPUT {
    DWORD type;   // INPUT_MOUSE (0), INPUT_KEYBOARD (1), INPUT_HARDWARE (2)
    union {
        MOUSEINPUT    mi;
        KEYBDINPUT    ki;
        HARDWAREINPUT hi;
    } DUMMYUNIONNAME;
} INPUT;

typedef struct tagKEYBDINPUT {
    WORD  wVk;        // virtual key code (0 if using wScan)
    WORD  wScan;      // scan code (0 if using wVk)
    DWORD dwFlags;    // KEYEVENTF_KEYUP, KEYEVENTF_SCANCODE, KEYEVENTF_UNICODE
    DWORD time;       // 0 for system default
    ULONG_PTR dwExtraInfo;
} KEYBDINPUT;

typedef struct tagMOUSEINPUT {
    LONG  dx;         // x movement or absolute position
    LONG  dy;         // y movement or absolute position
    DWORD mouseData;  // wheel delta, or XBUTTON1/XBUTTON2
    DWORD dwFlags;    // MOUSEEVENTF_* flags
    DWORD time;
    ULONG_PTR dwExtraInfo;
} MOUSEINPUT;
```

### Keyboard Input Examples

```c
// press and release a single key
void send_key(WORD vk) {
    INPUT inputs[2] = {0};

    // key down
    inputs[0].type = INPUT_KEYBOARD;
    inputs[0].ki.wVk = vk;

    // key up
    inputs[1].type = INPUT_KEYBOARD;
    inputs[1].ki.wVk = vk;
    inputs[1].ki.dwFlags = KEYEVENTF_KEYUP;

    SendInput(2, inputs, sizeof(INPUT));
}

// type a string character by character
void send_string(const char *str) {
    for (size_t i = 0; str[i]; i++) {
        INPUT inputs[2] = {0};

        inputs[0].type = INPUT_KEYBOARD;
        inputs[0].ki.wVk = 0;
        inputs[0].ki.wScan = str[i];
        inputs[0].ki.dwFlags = KEYEVENTF_UNICODE;

        inputs[1].type = INPUT_KEYBOARD;
        inputs[1].ki.wVk = 0;
        inputs[1].ki.wScan = str[i];
        inputs[1].ki.dwFlags = KEYEVENTF_UNICODE | KEYEVENTF_KEYUP;

        SendInput(2, inputs, sizeof(INPUT));
    }
}

// Ctrl+C
void send_ctrl_c(void) {
    INPUT inputs[4] = {0};

    inputs[0].type = INPUT_KEYBOARD;
    inputs[0].ki.wVk = VK_CONTROL;

    inputs[1].type = INPUT_KEYBOARD;
    inputs[1].ki.wVk = 'C';

    inputs[2].type = INPUT_KEYBOARD;
    inputs[2].ki.wVk = 'C';
    inputs[2].ki.dwFlags = KEYEVENTF_KEYUP;

    inputs[3].type = INPUT_KEYBOARD;
    inputs[3].ki.wVk = VK_CONTROL;
    inputs[3].ki.dwFlags = KEYEVENTF_KEYUP;

    SendInput(4, inputs, sizeof(INPUT));
}
```

### Mouse Input Examples

```c
// move mouse to absolute screen position
void mouse_move(int x, int y) {
    INPUT input = {0};
    input.type = INPUT_MOUSE;
    input.mi.dx = x * 65535 / GetSystemMetrics(SM_CXSCREEN);
    input.mi.dy = y * 65535 / GetSystemMetrics(SM_CYSCREEN);
    input.mi.dwFlags = MOUSEEVENTF_MOVE | MOUSEEVENTF_ABSOLUTE;
    SendInput(1, &input, sizeof(INPUT));
}

// left click at current position
void mouse_click(void) {
    INPUT inputs[2] = {0};

    inputs[0].type = INPUT_MOUSE;
    inputs[0].mi.dwFlags = MOUSEEVENTF_LEFTDOWN;

    inputs[1].type = INPUT_MOUSE;
    inputs[1].mi.dwFlags = MOUSEEVENTF_LEFTUP;

    SendInput(2, inputs, sizeof(INPUT));
}
```

### MOUSEEVENTF Flags

| Flag                        | Value    | Description                    |
|-----------------------------|---------|--------------------------------|
| `MOUSEEVENTF_MOVE`         | `0x0001`| Mouse moved.                   |
| `MOUSEEVENTF_LEFTDOWN`     | `0x0002`| Left button down.              |
| `MOUSEEVENTF_LEFTUP`       | `0x0004`| Left button up.                |
| `MOUSEEVENTF_RIGHTDOWN`    | `0x0008`| Right button down.             |
| `MOUSEEVENTF_RIGHTUP`      | `0x0010`| Right button up.               |
| `MOUSEEVENTF_MIDDLEDOWN`   | `0x0020`| Middle button down.            |
| `MOUSEEVENTF_MIDDLEUP`     | `0x0040`| Middle button up.              |
| `MOUSEEVENTF_WHEEL`        | `0x0800`| Wheel rotated (mouseData = delta). |
| `MOUSEEVENTF_HWHEEL`       | `0x1000`| Horizontal wheel.              |
| `MOUSEEVENTF_ABSOLUTE`     | `0x8000`| dx/dy are absolute (0–65535).  |

### Legacy: keybd_event / mouse_event

Deprecated but still functional. `SendInput` is preferred.

```c
// keybd_event — press 'A'
keybd_event('A', 0, 0, 0);              // key down
keybd_event('A', 0, KEYEVENTF_KEYUP, 0); // key up

// mouse_event — right click
mouse_event(MOUSEEVENTF_RIGHTDOWN, 0, 0, 0, 0);
mouse_event(MOUSEEVENTF_RIGHTUP, 0, 0, 0, 0);
```

**Gotcha**: `SendInput` atomically injects all inputs in the array. Other threads can't interleave between them. `keybd_event`/`mouse_event` have no such guarantee — another thread could inject input between your down/up events.

---

## Virtual Key Codes (VK_*)

### Common Keys

| Constant         | Value  | Key                      |
|------------------|--------|--------------------------|
| `VK_LBUTTON`     | `0x01` | Left mouse button        |
| `VK_RBUTTON`     | `0x02` | Right mouse button       |
| `VK_MBUTTON`     | `0x04` | Middle mouse button      |
| `VK_BACK`        | `0x08` | Backspace                |
| `VK_TAB`         | `0x09` | Tab                      |
| `VK_RETURN`      | `0x0D` | Enter                    |
| `VK_SHIFT`       | `0x10` | Shift (either)           |
| `VK_CONTROL`     | `0x11` | Ctrl (either)            |
| `VK_MENU`        | `0x12` | Alt (either)             |
| `VK_PAUSE`       | `0x13` | Pause                    |
| `VK_CAPITAL`     | `0x14` | Caps Lock                |
| `VK_ESCAPE`      | `0x1B` | Escape                   |
| `VK_SPACE`       | `0x20` | Spacebar                 |
| `VK_PRIOR`       | `0x21` | Page Up                  |
| `VK_NEXT`        | `0x22` | Page Down                |
| `VK_END`         | `0x23` | End                      |
| `VK_HOME`        | `0x24` | Home                     |
| `VK_LEFT`        | `0x25` | Left arrow               |
| `VK_UP`          | `0x26` | Up arrow                 |
| `VK_RIGHT`       | `0x27` | Right arrow              |
| `VK_DOWN`        | `0x28` | Down arrow               |
| `VK_SNAPSHOT`    | `0x2C` | Print Screen             |
| `VK_INSERT`      | `0x2D` | Insert                   |
| `VK_DELETE`      | `0x2E` | Delete                   |

### Alphanumeric (0x30–0x5A)

`'0'`–`'9'` = `0x30`–`0x39`, `'A'`–`'Z'` = `0x41`–`0x5A`. Use the character literal directly.

### Windows Keys

| Constant         | Value  | Key                      |
|------------------|--------|--------------------------|
| `VK_LWIN`        | `0x5B` | Left Windows             |
| `VK_RWIN`        | `0x5C` | Right Windows            |
| `VK_APPS`        | `0x5D` | Applications (context menu) |
| `VK_SLEEP`       | `0x5F` | Sleep                    |

### Numpad

| Constant         | Value  | Key                      |
|------------------|--------|--------------------------|
| `VK_NUMPAD0`–`VK_NUMPAD9` | `0x60`–`0x69` | Numpad 0–9 |
| `VK_MULTIPLY`    | `0x6A` | Numpad *                 |
| `VK_ADD`         | `0x6B` | Numpad +                 |
| `VK_SUBTRACT`    | `0x6D` | Numpad -                 |
| `VK_DECIMAL`     | `0x6E` | Numpad .                 |
| `VK_DIVIDE`      | `0x6F` | Numpad /                 |

### Function Keys

`VK_F1`–`VK_F24` = `0x70`–`0x87`.

### Modifier Variants

| Constant         | Value  | Key                      |
|------------------|--------|--------------------------|
| `VK_LSHIFT`      | `0xA0` | Left Shift               |
| `VK_RSHIFT`      | `0xA1` | Right Shift              |
| `VK_LCONTROL`    | `0xA2` | Left Ctrl                |
| `VK_RCONTROL`    | `0xA3` | Right Ctrl               |
| `VK_LMENU`       | `0xA4` | Left Alt                 |
| `VK_RMENU`       | `0xA5` | Right Alt                |

---

## Key State

### GetAsyncKeyState

```c
SHORT GetAsyncKeyState(int vKey);
```

- Bit 15 (MSB): key is currently down.
- Bit 0 (LSB): key was pressed since last call (unreliable across processes).

```c
// check if left mouse button is currently held
if (GetAsyncKeyState(VK_LBUTTON) & 0x8000) {
    printf("Left mouse button is down\n");
}

// poll for Escape key
while (!(GetAsyncKeyState(VK_ESCAPE) & 0x8000)) {
    Sleep(10);
}
printf("Escape pressed\n");
```

### GetKeyState

```c
SHORT GetKeyState(int nVirtKey);
```

Returns the key state **at the time of the last message retrieved** by the calling thread. Not real-time like `GetAsyncKeyState`.

- Bit 15: key is down.
- Bit 0: toggle state (Caps Lock, Num Lock, etc.).

```c
// check if Caps Lock is on
if (GetKeyState(VK_CAPITAL) & 0x0001) {
    printf("Caps Lock is ON\n");
}
```

---

## Low-Level Hooks

### SetWindowsHookExA

```c
HHOOK SetWindowsHookExA(
    int       idHook,       // hook type
    HOOKPROC  lpfn,         // callback
    HINSTANCE hmod,         // DLL instance (NULL for thread-local hooks)
    DWORD     dwThreadId    // 0 for all threads (global hook)
);
```

For global low-level hooks (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`), set `hmod = GetModuleHandleA(NULL)` and `dwThreadId = 0`.

**Gotcha**: Low-level hooks (LL) run in the thread that installed them, not in the target thread. Your thread MUST have a message loop or the hook won't fire.

### WH_KEYBOARD_LL

```c
LRESULT CALLBACK keyboard_hook(int nCode, WPARAM wParam, LPARAM lParam) {
    if (nCode == HC_ACTION) {
        KBDLLHOOKSTRUCT *kb = (KBDLLHOOKSTRUCT *)lParam;
        const char *action = (wParam == WM_KEYDOWN || wParam == WM_SYSKEYDOWN)
            ? "DOWN" : "UP";
        printf("VK=0x%02lX scan=0x%02lX %s\n", kb->vkCode, kb->scanCode, action);

        // to block the keystroke, return 1 without calling CallNextHookEx
        // (use responsibly)
    }
    return CallNextHookEx(NULL, nCode, wParam, lParam);
}
```

`KBDLLHOOKSTRUCT`:
```c
typedef struct tagKBDLLHOOKSTRUCT {
    DWORD vkCode;      // virtual key code
    DWORD scanCode;    // hardware scan code
    DWORD flags;       // LLKHF_EXTENDED, LLKHF_INJECTED, LLKHF_UP, etc.
    DWORD time;        // timestamp
    ULONG_PTR dwExtraInfo;
} KBDLLHOOKSTRUCT;
```

Flag bits: `LLKHF_EXTENDED` (0x01), `LLKHF_INJECTED` (0x10), `LLKHF_ALTDOWN` (0x20), `LLKHF_UP` (0x80).

### WH_MOUSE_LL

```c
LRESULT CALLBACK mouse_hook(int nCode, WPARAM wParam, LPARAM lParam) {
    if (nCode == HC_ACTION) {
        MSLLHOOKSTRUCT *ms = (MSLLHOOKSTRUCT *)lParam;
        const char *action = "UNKNOWN";
        switch (wParam) {
            case WM_LBUTTONDOWN: action = "LDOWN"; break;
            case WM_LBUTTONUP:   action = "LUP"; break;
            case WM_RBUTTONDOWN: action = "RDOWN"; break;
            case WM_RBUTTONUP:   action = "RUP"; break;
            case WM_MOUSEMOVE:   action = "MOVE"; break;
            case WM_MOUSEWHEEL:  action = "WHEEL"; break;
        }
        printf("Mouse %s at (%ld, %ld)\n", action, ms->pt.x, ms->pt.y);
    }
    return CallNextHookEx(NULL, nCode, wParam, lParam);
}
```

### Full Keylogger-style Hook Example

```c
#include <windows.h>
#include <stdio.h>

HHOOK g_hook;

LRESULT CALLBACK ll_keyboard_proc(int nCode, WPARAM wParam, LPARAM lParam) {
    if (nCode == HC_ACTION && (wParam == WM_KEYDOWN || wParam == WM_SYSKEYDOWN)) {
        KBDLLHOOKSTRUCT *kb = (KBDLLHOOKSTRUCT *)lParam;

        // get the window that has focus
        HWND fg = GetForegroundWindow();
        char title[128] = {0};
        GetWindowTextA(fg, title, sizeof(title));

        // translate VK to character
        BYTE keystate[256];
        GetKeyboardState(keystate);
        char ch[4] = {0};
        int result = ToAscii(kb->vkCode, kb->scanCode, keystate, (LPWORD)ch, 0);

        if (result == 1) {
            printf("[%s] %c (VK=0x%02lX)\n", title, ch[0], kb->vkCode);
        } else {
            printf("[%s] VK=0x%02lX\n", title, kb->vkCode);
        }
    }
    return CallNextHookEx(g_hook, nCode, wParam, lParam);
}

int main(void) {
    g_hook = SetWindowsHookExA(WH_KEYBOARD_LL, ll_keyboard_proc,
                                GetModuleHandleA(NULL), 0);
    if (!g_hook) {
        printf("SetWindowsHookEx failed: %lu\n", GetLastError());
        return 1;
    }

    printf("Hook installed. Press Ctrl+C to exit.\n");

    // message loop — REQUIRED for LL hooks
    MSG msg;
    while (GetMessageA(&msg, NULL, 0, 0)) {
        TranslateMessage(&msg);
        DispatchMessageA(&msg);
    }

    UnhookWindowsHookEx(g_hook);
    return 0;
}
```

**Gotcha**: The LL hook callback must return quickly (< ~300ms). If your hook proc takes too long, Windows silently removes it. Don't do heavy processing in the callback — buffer events and process them in another thread.

---

## Message Loop Basics

```c
MSG msg;
while (GetMessageA(&msg, NULL, 0, 0) > 0) {
    TranslateMessage(&msg);   // converts WM_KEYDOWN to WM_CHAR
    DispatchMessageA(&msg);   // calls the window proc
}
// GetMessage returns 0 on WM_QUIT, -1 on error
```

### PeekMessageA (non-blocking)

```c
MSG msg;
while (1) {
    while (PeekMessageA(&msg, NULL, 0, 0, PM_REMOVE)) {
        if (msg.message == WM_QUIT) goto done;
        TranslateMessage(&msg);
        DispatchMessageA(&msg);
    }
    // do other work between messages
}
done:;
```

---

## MessageBoxA

```c
int MessageBoxA(
    HWND   hWnd,       // owner window, or NULL
    LPCSTR lpText,     // message body
    LPCSTR lpCaption,  // title bar text
    UINT   uType       // buttons + icon flags
);
```

### Button Flags

| Flag                | Value | Buttons                      |
|---------------------|-------|------------------------------|
| `MB_OK`             | `0`   | OK                           |
| `MB_OKCANCEL`       | `1`   | OK, Cancel                   |
| `MB_ABORTRETRYIGNORE`| `2` | Abort, Retry, Ignore         |
| `MB_YESNOCANCEL`    | `3`   | Yes, No, Cancel              |
| `MB_YESNO`          | `4`   | Yes, No                      |
| `MB_RETRYCANCEL`    | `5`   | Retry, Cancel                |

### Icon Flags (combine with `|`)

| Flag                  | Value    | Icon            |
|-----------------------|---------|-----------------|
| `MB_ICONERROR`        | `0x10`  | Red X           |
| `MB_ICONWARNING`      | `0x30`  | Yellow triangle |
| `MB_ICONINFORMATION`  | `0x40`  | Blue i          |
| `MB_ICONQUESTION`     | `0x20`  | Question mark   |

### Other Flags

| Flag                   | Value      | Description                        |
|------------------------|-----------|-------------------------------------|
| `MB_TOPMOST`           | `0x40000` | Always on top.                     |
| `MB_SETFOREGROUND`     | `0x10000` | Bring to foreground.               |
| `MB_DEFAULT_DESKTOP_ONLY` | `0x20000` | Only show on default desktop.   |

### Return Values

| Constant    | Value | Button clicked |
|-------------|-------|----------------|
| `IDOK`      | 1     | OK             |
| `IDCANCEL`  | 2     | Cancel         |
| `IDABORT`   | 3     | Abort          |
| `IDRETRY`   | 4     | Retry          |
| `IDIGNORE`  | 5     | Ignore         |
| `IDYES`     | 6     | Yes            |
| `IDNO`      | 7     | No             |

```c
int result = MessageBoxA(NULL, "Delete everything?", "Confirm",
                          MB_YESNO | MB_ICONWARNING | MB_TOPMOST);
if (result == IDYES) {
    // proceed
}
```

---

## General Gotchas

1. **UIPI (User Interface Privilege Isolation)**: A lower-integrity process cannot send messages to a higher-integrity window. A medium-integrity app cannot `SendMessage` to an elevated (high-integrity) window. Use `ChangeWindowMessageFilter` or `ChangeWindowMessageFilterEx` to allow specific messages.
2. **`SendMessage` across processes** can deadlock if both processes send to each other synchronously. Use `SendMessageTimeout` or `PostMessage` for cross-process communication.
3. **`SendInput` requires the desktop** — it fails if the desktop is locked or a secure desktop (UAC prompt, login screen) is active. It also fails if the calling process is in a different window station.
4. **`SetWindowsHookEx` with `WH_KEYBOARD_LL`/`WH_MOUSE_LL`** must run in a thread with a message loop. No message loop = no hook callbacks.
5. **Window handles (HWND)** can be recycled. Don't cache them long-term — always verify with `IsWindow()` before use.
6. **`GetWindowText` vs `WM_GETTEXT`**: `GetWindowTextA` is safe for cross-process use (it special-cases other processes to avoid hangs). `SendMessage(WM_GETTEXT)` directly can hang on unresponsive windows.
7. **32-bit vs 64-bit**: `SetWindowLongPtr` is the correct function. `SetWindowLong` truncates 64-bit pointers. Always use the `Ptr` variant.
8. **DPI awareness**: On high-DPI displays, coordinates may not match pixel coordinates unless your process is DPI-aware. Call `SetProcessDpiAwareness` or declare in manifest.
