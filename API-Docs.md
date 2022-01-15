### Window

#### Initializing the API

```
void swapi_init(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow);
```

| Parameter   | Type       |
| :---------- | :--------- |
| `hInstance` | `HINSTANCE` |
| `hPrevInstance` | `HINSTANCE` |
| `lpCmdLine` | `LPSTR` |
| `nCmdShow` | `int` |

You need to use the start function of the typical Windows API, and pass all the parameters the function receives. Like this:

Example:

```
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow){
    swapi_init(hInstance, hPrevInstance, lpCmdLine, nCmdShow);
}
```


#### Setting some window properties

```
HWND swapi_createwindow(LPCWSTR classname, LPCWSTR windowname, int positionx, int positiony, int width, int height);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `classname`      | `LPCWSTR` | The class name |
| `windowname`      | `LPCWSTR` | The window name |
| `positionx`      | `int` | The position of the window, in the x axis |
| `positiony`      | `int` | The position of the window, in the y axis |
| `width`      | `int` | The width of the window |
| `height`      | `int` | The height of the window |

Example:

```
swapi_createwindow(L"window", L"window", 0, 0, 600, 600);
```

Returns the HWND value that corresponds to the window. You are going to need this value to, for example, add a button to the window.

#### Changing the style of the window 

```
void swapi_changestyle(DWORD newstyle);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `newstyle`      | `DWORD` | Here you put the styles you want |

The styles are the same as in the Windows API. You can read here the Microsoft documentation:

https://docs.microsoft.com/en-us/windows/win32/winmsg/window-styles

Example (1 style):

```
swapi_changestyle(WS_DISABLED);
```

Example (2+ styles) (You have to put a | after every style you decide to use):

```
swapi_changestyle(WS_DISABLED | WS_MAXIMIZE);
```

#### Changing the cursor

```
void swapi_changecursor(char *name);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `name`      | `char *` | Put here the name of the corresponding cursor name |

Names of the cursors:

- appstarting
- arrow
- ibeam
- wait
- cross
- uparrow
- sizenwse
- sizenesw
- sizewe
- sizens
- sizeall
- no
- hand
- help

Example:

```
swapi_changecursor("wait");
```

#### Changing the icon

```
void swapi_changeicon(char *name);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `name`      | `char *` | Put here the name of the corresponding icon name |

Names of the icons:

- application
- hand
- question
- exclamation
- asterisk
- winlogo
- shield
- warning
- error
- information

Example:

```
swapi_changeicon("error");
```

#### Adding quit events to the window

```
void swapi_addwindowevent(char *windowevent, void (*func)());
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `windowevent`      | `char *` | Put here the name of the corresponding window event you want to add |
| `func`      | `void (*)()` | Put here the address of the function that is going to run when the event added is fired |

Names of the window events that exist:

- null
- create
- move
- size
- activate
- setfocus
- killfocus
- enable
- setredraw
- settext
- gettext
- gettextlength
- paint
- close
- queryendsession
- queryopen
- endsession
- quit
- erasebkgnd
- syscolorchange
- showwindow
- wininitchange
- settingchange
- devmodechange
- activateapp
- fontchange
- timechange
- cancelmode
- setcursor
- mouseactivate
- childactivate
- queuesync
- getminmaxinfo

Example:

```
swapi_addwindowevent("null", &event);
```

#### Showing the window

```
void swapi_showwindow();
```

(This method will interrupt all the code after the function, so if you want to do code after the window is created, you can set a create event, and run a function when it is triggered)

Example:

```
swapi_showwindow();
```

#### Destroying the window

```
void swapi_destroywindow();
```

Example:

```
swapi_destroywindow();
```

### Basic Elements

#### Adding an element

```
void swapi_addbselement(HWND winhwnd, LPCTSTR elemtext, int x, int y, int width, int height);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `winhwnd`      | `HWND` | Put here the window handler of the window displayed. |
| `elemtext`      | `LPCTSTR` | Put here the text that the element is going to display. |
| `x`      | `int` | The position of the window, in the x axis |
| `y`      | `int` | The position of the window, in the y axis |
| `width`      | `int` | The width of the window |
| `height`      | `int` | The height of the window |

Example:

```
swapi_addbselement(hwnd, "", 10, 10, 100, 20);
```

#### Adding an element event

(This function, when used, has to be runned after showing the element)

```
void swapi_addbselemevent(HWND hwnd, void(*func)());
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `hwnd`      | `HWND` | Put here the hwnd value of the element returned in showing element |
| `func`      | `void(*)()` | Put here the function that is going to run when the event is triggered. |

Example:

```
swapi_addbselement(hwnd, "", 10, 10, 100, 20);
```

#### Showing an element

```
HWND swapi_showbselement(char *type, LPCWSTR path);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `type`      | `char *` | Put here the type of the element. |
| `path`      | `LPCWSTR` | Put here the path of the element (if the element requires a path for ex. image). |

Types of elements:

- button
- textfield
- image

If you are using an image, it has to be a bitmap

Returns:

The hwnd value of the element, which can be using for deleting it, for example.

Example:

```
HWND btnhwnd = swapi_showbselement("button");
```

Image example:

```
HWND btnhwnd = swapi_showbselement("image", L"image.bmp");
```

#### Destroying an element

```
void swapi_destroybselement(HWND hwnd);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `hwnd`      | `HWND` | Put here the hwnd value of the element. |

Example:

```
swapi_addbselement(hwnd, "", 10, 10, 100, 20);
```

### Menus

Before anything, what is menus?

Look at the top of, for example, the VSCode window. If you are using this library, you must be a programmer, and you at least have to use it for something. So, you see the thing that says File, Edit, Selection, ..., right? That's the menu! And you can create it now using this library.

#### Initializing the menu

```
void swapi_initmenu();
```

Example:

```
swapi_initmenu();
```

#### Initializing a submenu

```
void swapi_initsubmenu();
```

Example:

```
swapi_initsubmenu();
```

#### Adding a submenu option

```
int swapi_addsubmnoption(char *option);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `option`      | `char *` | Put here the text of the option. |

Example:

```
int optionnum = swapi_addsubmncatgryoption("New");
```

#### Adding a submenu option event

```
void swapi_addsubmnoptevent(int mnoptnum, void(*func)());
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `mnoptnum`      | `int` | Put here the number that corresponds to the option. |
| `func`      | `void(*)()` | Put here the function that is going to execute when the event is triggered. |

Example:

```
int optionnum = swapi_addsubmncatgryoption("New");
```

#### Adding the submenu

(We first initialized the submenu, now we need to add the submenu, by setting a name to it)

```
void swapi_addsubmenu(char *name);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `mnoptnum`      | `int` | Put here the name of the submenu. |

Example:

```
swapi_addsubmenu("File");
```

#### Showing the menu

```
void swapi_showmenu(HWND winhwnd);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `winhwnd`      | `HWND` | Put here the window handler of the window displayed. |

Example:

```
swapi_showmenu(hwnd); 
```

#### Adding a submenu separator

```
void swapi_addsubmnseparator();
```

Example:

```
swapi_addsubmnseparator();
```

### Popups

#### Creating a popup

```
void swapi_createmsgbox(HWND winhwnd, LPCTSTR msgboxtext, LPCTSTR msgboxname, UINT msgboxtype);
```

| Parameter   | Type       | Description                                   |
| :---------- | :--------- | :------------------------------------------ |
| `winhwnd`      | `HWND` | Put here the window handler of the window displayed. |
| `msgboxtext`      | `LPCTSTR` | Put here the text of the popup. |
| `msgboxname`      | `LPCTSTR` | Put here the name of the popup. |
| `msgboxtype`      | `UINT` | Put here the type of popup you want (buttons, icon, etc) |

Types of popup:

Here is a link to microsoft, that has all the possible styles a popup can have.

https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-messagebox

Example:

```
swapi_createmsgbox(hwnd, "How are you?", "Hello!", MB_YESNO);
```

#### Showing a popup

Once created, we can show our popup.

```
int swapi_showmsgbox();
```

This function returns the value returned from the message box, which is also explained well in the microsoft link (see "Creating a popup").

Example:

```
int resultcode = swapi_showmsgbox();
```
