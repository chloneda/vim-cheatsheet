<div align='center'>
    <h1>Vim command cheat sheet</h1>
</div>

<p align="center">
    <a href="./README.md">简体中文</a> • <a href="./README_EN.md">English</a>
</p>

<!--
<div style="background:#f6f8fa;border:1px solid #e1e4e8;border-radius:6px;padding:14px 18px;font-size:12.5px;">
<div style="display:grid;grid-template-columns:60px 1fr;gap:4px 12px;padding:3px 0;"><span style="color:#6a737d;">Source:</span><span>Vim command cheat sheet (vim-cheatsheet)</span></div>
<div style="display:grid;grid-template-columns:60px 1fr;gap:4px 12px;padding:3px 0;"><span style="color:#6a737d;">Author:</span><span>chloneda</span></div>
<div style="display:grid;grid-template-columns:60px 1fr;gap:4px 12px;padding:3px 0;"><span style="color:#6a737d;">Repos:</span><span><a href="https://github.com/chloneda/vim-cheatsheet">github.com/chloneda/vim-cheatsheet</a> | <a href="https://gitee.com/chloneda/vim-cheatsheet">gitee.com/chloneda/vim-cheatsheet</a></span></div>
<div style="display:grid;grid-template-columns:60px 1fr;gap:4px 12px;padding:3px 0;"><span style="color:#6a737d;">License:</span><span>MIT License © 2021 chloneda</span></div>
<div style="display:grid;grid-template-columns:60px 1fr;gap:4px 12px;padding:3px 0;"><span style="color:#6a737d;">Version:</span><span>2626e2b (2026-12-05)</span></div>
<div style="border-top:1px dashed #e1e4e8;margin-top:8px;padding-top:8px;color:#6a737d;font-size:11.5px;"><span>Community-compiled quick reference, not official Vim documentation; refer to Vim's official <code>:help</code> for command semantics.</span></div>
</div>
-->

> Introduction: Vim command cheat sheets, an annotated vimrc, classic Vim keyboard diagrams and practical Vim books. Markdown format, table-of-contents lookup, systematic learning, a toolkit of Vim configuration tools, and a quick way to get familiar with Vim. ✨

- [Vim-cheatsheet - GitHub](https://github.com/chloneda/vim-cheatsheet) | [Vim-cheatsheet - Gitee](https://gitee.com/chloneda/vim-cheatsheet)
- [Vim official website](https://www.vim.org/) | [Vim GitHub](https://github.com/vim/vim) | [Vim Chinese documentation](https://github.com/yianwillis/vimcdoc)
- [Cross-platform vimrc](./vimrc) | [Vim toolkit](resources/vim-tools.md)


## Table of contents

> ⚡ Just need the most common commands? Jump to [Quick reference](#quick-reference).

| Basics and editing | Files and windows | Advanced features and automation | Configuration and helpers | Reference and resources                           |
| :--- | :--- | :--- | :--- |:--------------------------------------------------|
| [Repeats](#repeats) | [Open files](#open-files) | [Macro recording](#macro-recording) | [Vim config file](#vim-config-file) | [Help information](#help-information)             |
| [Cursor motions](#cursor-motions) | [Save and exit](#save-and-exit) | [Other commands](#other-commands) | [Popular plugins](#popular-plugins) | [Fun stuff](#fun-stuff)                           |
| [Insert mode](#insert-mode) | [File comparison](#file-comparison) | [Command history](#command-history) | [Vim modes](#vim-modes) | [Conventions](#conventions)                       |
| [Insert mode commands](#insert-mode-commands) | [File operations](#file-operations) | [Registers](#registers) | [External commands](#external-commands) | [Key notation](#key-notation)                     |
| [Autocomplete](#autocomplete) | [Buffers](#buffers) | [GUI commands](#gui-commands) | [Autocommands](#autocommands) | [Online resources](#online-resources)             |
| [Text editing](#text-editing) | [Split windows](#split-windows) | [Quickfix window](#quickfix-window) | [File encoding](#file-encoding) | [Tips](#tips)                                     |
| [Text objects](#text-objects) | [Tab pages](#tab-pages) | [Spell check](#spell-check) | [File encryption and decryption](#file-encryption-and-decryption) | [Books](#books)                                   |
| [Move text](#move-text) | [Vim marks](#vim-marks) | [Code folding](#code-folding) | [File explorer](#file-explorer) | [Vim keyboard diagram](#vim-keyboard-diagram)     |
| [Text formatting](#text-formatting) | [Visual mode](#visual-mode) | [Comment commands](#comment-commands) | | [References](#references)                         |
| [Copy and paste](#copy-and-paste) | [Search and replace](#search-and-replace) | | | |
| [Undo and redo](#undo-and-redo) | | | |                                                   |


## Quick reference

The 20 most common commands, start here; full categories in the table of contents above.

```bash
i  a  o             # insert mode (before / after cursor, new line below)
<Esc>               # back to Normal mode
:w  :q  :wq         # save / quit / save and quit
:q!                 # force quit, discard changes
h j k l             # left down up right
w  b  e             # word motions (next start / prev start / end)
0  ^  $             # line start / first non-blank / line end
gg  G               # first / last line of file
dd  yy  p           # delete line / yank line / paste
ciw  ci(  ci"       # change word / inside parens / inside quotes
u  Ctrl+r           # undo / redo
.                   # repeat the last change
/pattern  n  N      # search / next / previous match
:%s/old/new/g       # replace in whole file
v  V  Ctrl+v        # visual / linewise / blockwise
:ls  :b name        # list buffers / switch by name
:sp  :vs            # horizontal / vertical split
Ctrl+w h/j/k/l      # move between windows
qa  @a              # record macro a / play macro a
:help {topic}       # get help, e.g. :help iw
```

[↑ Back to contents](#table-of-contents)



## Repeats

```bash
.                   # The dot command: repeat the last change
N{command}          # Repeat a command N times, e.g. 10k moves the cursor up 10 lines
```

Tip: macros and regular expressions also help reduce repetitive operations.

[↑ Back to contents](#table-of-contents)


## Cursor motions

> **Note: in Normal mode any motion can be repeated with a count.**

```bash
                    # -------------------- Unit level --------------------
h                   # Move left, same as <Left> (h is on the left)
j                   # Move down, same as <Down>
k                   # Move up, same as <Up>
l                   # Move right, same as <Right> (l is on the right)
                    # -------------------- Word level --------------------
w                   # Forward to the start of the next word (w: word)
W                   # Forward to the start of the next WORD (W: Word)
e                   # Forward to the end of the next word (e: end)
E                   # Forward to the end of the next WORD (E: End)
b                   # Backward to the start of the previous word (b: backward)
B                   # Backward to the start of the previous WORD (B: Backward)
                    # -------------------- Line level ---------------------
0                   # To the start of the line (the digit 0), same as <Home>
^                   # To the first non-blank character of the line (0w is easier to type)
$                   # To the end of the line, same as <End>
gg                  # To the first line, same as Ctrl+<Home>
G                   # To the last line, same as Ctrl+<End>
[N]G                # To line N, e.g. 10G goes to line 10
:N                  # To line N, e.g. :10<Enter> goes to line 10
N|                  # To column N of the current line
{count}%            # To {count} percent of the file, e.g. 10% goes to 10% of the file
<Enter>             # To the first non-blank character of the next line
N<Enter>            # Move the cursor down N lines
ge                  # Backward to the end of the previous word
gE                  # Backward to the end of the previous WORD
)                   # Forward one sentence
(                   # Backward one sentence
}                   # Forward one paragraph (paragraphs are separated by blank lines)
{                   # Backward one paragraph
+                   # To the first non-blank character of the next line, same as <Enter>
-                   # To the first non-blank character of the previous line
H                   # To the top line of the screen (H: High)
M                   # To the middle line of the screen (M: Middle)
L                   # To the bottom line of the screen (L: Low)
gm                  # To the middle of the screen line
gj                  # Down one screen line (respects line wrapping, unlike j)
gk                  # Up one screen line (respects line wrapping, unlike k)
<S+Up>              # Hold <Shift> and press <Up> to scroll a page up
<S+Down>            # Hold <Shift> and press <Down> to scroll a page down
<S+Left>            # Insert mode only: one word left. Normal mode has no default mapping for this
<S+Right>           # Insert mode only: one word right. Normal mode has no default mapping for this
:ju[mps]            # Print the jump list
:cle[arjumps]       # Clear the jump list of the current window
                    # -------------------- Screen level -------------------
zz                  # Center the cursor line on the screen
zt                  # Put the cursor line at the top of the screen
zb                  # Put the cursor line at the bottom of the screen
Ctrl+e              # Scroll the window one line down (the text moves up; e: extra line)
Ctrl+y              # Scroll the window one line up (the text moves down)
Ctrl+u              # Scroll the window half a page up
Ctrl+d              # Scroll the window half a page down
Ctrl+f              # Scroll the window one page down (forward)
Ctrl+b              # Scroll the window one page up (backward)
                    # -------------------- Programming assistance ------------
%                   # Jump to the matching {} () []. Jumping between if/else needs the matchit plugin (:packadd matchit)
gd                  # Jump to the local definition of the word under the cursor
gD                  # Jump to the global definition of the word under the cursor
gf                  # Open the file whose name is under the cursor
[[                  # Back to the previous '{' in the first column (the start of the previous top-level function)
]]                  # Forward to the next '{' in the first column (the start of the next top-level function)
[m                  # Back to the start of the previous method
]m                  # Forward to the start of the next method
[M                  # Back to the end of the previous method
]M                  # Forward to the end of the next method
[{                  # Back to the previous unmatched {
]}                  # Forward to the next unmatched }
[(                  # Back to the previous unmatched (
])                  # Forward to the next unmatched )
[c                  # Back to the previous difference (in diff mode)
]c                  # Forward to the next difference (in diff mode)
][                  # Forward to the next '}' in the first column
[]                  # Back to the previous '}' in the first column
[/                  # Back to the start of the previous C comment (/* */ only)
]/                  # Forward to the end of the next C comment
]#                  # Forward to the next unmatched #else or #endif
[#                  # Back to the previous unmatched #if, #ifdef or #else
```

Tip: for fast navigation within and between files, make good use of Vim **marks** and **tab pages**.

[↑ Back to contents](#table-of-contents)


## Insert mode

```bash
i                   # Enter Insert mode before the cursor (i: insert)
I                   # Enter Insert mode before the first non-blank character of the line
a                   # Enter Insert mode after the cursor (a: append)
A                   # Enter Insert mode at the end of the line
o                   # Open a new line below and enter Insert mode
O                   # Open a new line above and enter Insert mode
s                   # Delete the character under the cursor and enter Insert mode
S                   # Delete the current line and enter Insert mode
gi                  # Enter Insert mode at the position of the last insert
gI                  # Enter Insert mode in column 1 of the current line
<Esc>               # Exit Insert mode
Ctrl+[              # Exit Insert mode, same as <Esc>
Ctrl+C              # Exit Insert mode, like <Esc> and Ctrl+[, but without checking abbreviations
```

[↑ Back to contents](#table-of-contents)


## Insert mode commands

> Note: Insert mode is entered with commands such as i, I, a, A, o, O, s and S.

```bash
<Up>                # Cursor up
<Down>              # Cursor down
<Left>              # Cursor left
<Right>             # Cursor right
<S+Up>              # Hold <Shift> and press <Up> to scroll a page up
<S+Down>            # Hold <Shift> and press <Down> to scroll a page down
<S+Left>            # Hold <Shift> and press <Left> to move one word back
<S+Right>           # Hold <Shift> and press <Right> to move one word forward
<PageUp>            # Page up
<PageDown>          # Page down
<Delete>            # Delete the character under the cursor
<Backspace>         # Delete the character before the cursor
<Home>              # To the start of the line
<End>               # To the end of the line
Ctrl+d              # Decrease the indent of the current line
Ctrl+f              # Re-indent the current line (like == in Normal mode)
Ctrl+t              # Increase the indent of the current line
Ctrl+h              # Delete the character before the cursor, same as <Backspace>
Ctrl+o              # Execute one Normal mode command and return to Insert mode
Ctrl+u              # Delete all characters in the current line before the cursor
Ctrl+w              # Delete the word before the cursor
Ctrl+\ Ctrl+O       # Like Ctrl+o, but the cursor stays where it is
Ctrl+R 0            # Insert the contents of register 0. Ctrl+R may be followed by any register name
Ctrl+R "            # Insert the unnamed register (like p in Insert mode)
Ctrl+R =            # Insert the result of an expression; type the expression after the =
Ctrl+R :            # Insert the last command-line command
Ctrl+R /            # Insert the last search pattern
Ctrl+v {char}       # Insert {char} literally
Ctrl+v {code}       # Insert the ASCII/Unicode character with the numeric code {code}, e.g. Ctrl+v 065
Ctrl+v 065          # Insert a decimal ASCII character (up to three digits); 065 is the character A
Ctrl+v x41          # Insert a hexadecimal ASCII character (two hex digits); x41 is the character A
Ctrl+v o101         # Insert an octal ASCII character (three digits); o101 is the character A
Ctrl+v u1234        # Insert a hexadecimal Unicode character (four hex digits)
Ctrl+v U12345678    # Insert a hexadecimal Unicode character (eight hex digits)
Ctrl+K {ch1} {ch2}  # Insert a digraph (see :h digraph), handy for symbols and some languages
```

[↑ Back to contents](#table-of-contents)


## Autocomplete

```bash
Ctrl+n              # Keyword completion in Insert mode, the most commonly used completion
Ctrl+P              # Keyword completion in Insert mode, searching backward
Ctrl+e              # While completing: stop and go back to the text typed before completion started

Ctrl+X              # Enter completion mode. All insert-mode completions start with Ctrl+X, same below
Ctrl+X Ctrl+L       # Whole lines
Ctrl+X Ctrl+N       # Keywords in the current buffer
Ctrl+X Ctrl+K       # Words from the 'dictionary' option
Ctrl+X Ctrl+T       # Words from the 'thesaurus' option
Ctrl+X Ctrl+F       # File names
Ctrl+X Ctrl+I       # Keywords in the current and included files
Ctrl+X Ctrl+]       # Tags
Ctrl+X Ctrl+D       # Definitions and macro names
Ctrl+X Ctrl+V       # Vim command-line
Ctrl+X Ctrl+U       # User-defined completion ('completefunc')
Ctrl+X Ctrl+S       # Spelling suggestions
Ctrl+X Ctrl+O       # Omni completion ('omnifunc')
```

[↑ Back to contents](#table-of-contents)


## Text editing

```bash
r                   # Replace the character under the cursor (r: replace)
R                   # Enter Replace mode until <Esc> is pressed
[N]s                # Delete [count] characters and start insert (same as cl)
[N]S                # Delete [count] lines and start insert (same as cc)
[N]x                # Cut (delete) [count] characters under and after the cursor, same as d[N]l
[n]X                # Cut (delete) [count] characters before the cursor, same as d[n]h

cc                  # Change the current line: delete it and enter insert mode, same as S
cw                  # Change the word from the cursor position (same as ce on a non-blank)
ciw                 # Change the word under the cursor
caw                 # Change the word under the cursor, including surrounding white space
c0                  # Change to the start of the line
c^                  # Change to the first non-blank character of the line
c$                  # Change to the end of the line
C                   # Change to the end of the line, same as c$
ci"                 # Change inside double quotes (i: inner, same below)
ci'                 # Change inside single quotes
cib                 # Change inside parentheses
cab                 # Change inside parentheses, including the parentheses
ci)                 # Change inside parentheses
ci]                 # Change inside square brackets
ciB                 # Change inside braces
caB                 # Change inside braces, including the braces
ci}                 # Change inside braces
cit                 # Change inside an XML/HTML tag
cis                 # Change the current sentence
c[N]w               # Change [count] words
c[N]l               # Change [count] characters to the right
c[N]h               # Change [count] characters to the left
[N]cc               # Change [count] lines
ct(                 # Change up to before the parenthesis

dd                  # Delete (cut) the current line; the line is stored in a register (d: delete = cut)
dd[N]p              # Delete the current line and paste it [count] times, handy for duplicating blank lines
d0                  # Delete (cut) to the start of the line
d^                  # Delete (cut) to the first non-blank character
d$                  # Delete (cut) to the end of the line
D                   # Delete (cut) to the end of the line, same as d$
dw                  # Delete (cut) the current word
diw                 # Delete (cut) the word under the cursor (iw: inner word)
daw                 # Delete (cut) the word under the cursor, including surrounding white space
d2w                 # Delete (cut) 2 words
d[N]w               # Delete (cut) [count] words, without surrounding white space (use d[N]aw to include it)
d[N]l               # Delete (cut) [count] characters to the right
d[N]h               # Delete (cut) [count] characters to the left
[N]dd               # Delete (cut) [count] lines starting with the current line
:Nd                 # Delete (cut) line N
:N,Md<CR>           # Delete (cut) lines N to M (<CR> is the <Enter> key)
di"                 # Delete (cut) inside double quotes
di'                 # Delete (cut) inside single quotes
dib                 # Delete (cut) inside parentheses
di)                 # Delete (cut) inside parentheses
dab                 # Delete (cut) inside parentheses, including the parentheses
di]                 # Delete (cut) inside square brackets
diB                 # Delete (cut) inside braces
di}                 # Delete (cut) inside braces
daB                 # Delete (cut) inside braces, including the braces
dit                 # Delete (cut) inside an XML/HTML tag
dis                 # Delete (cut) the current sentence
dt(                 # Delete (cut) up to before the parenthesis
dgg                 # Delete (cut) to the start of the file
d1G                 # Delete (cut) to the start of the file, same as above
dG                  # Delete (cut) to the end of the file
d}                  # Delete (cut) the next paragraph
d{                  # Delete (cut) the previous paragraph
d/f<CR>             # Advanced combination: delete from the cursor up to the next letter f (<CR> is the <Enter> key)

~                   # Toggle case
g~iw                # Toggle the case of the current word
gUiw                # Make the word uppercase
guiw                # Make the current word lowercase
guu                 # Make the whole line lowercase
gUU                 # Make the whole line uppercase
Ctrl+A              # Increment the number at or after the cursor
Ctrl+X              # Decrement the number at or after the cursor
```

[↑ Back to contents](#table-of-contents)


## Text objects

> **Note: text objects only work in Visual mode or after an operator**, e.g. select with **v**, delete with **d**, yank with **y** or change with **c**.

```bash
aw                  # A word including white space (aw: a word)
aW                  # A WORD including white space (aW: a Word)
iw                  # A word without white space (iw: inner word)
iW                  # A WORD without white space (iW: inner Word)
is                  # A sentence without white space after it (s: sentence)
as                  # A sentence including white space after it
ib                  # Inside a () block, from [( to ]) (b: block)
iB                  # Inside a {} block, from [{ to ]} (B: Block)
ab                  # A () block, from [( to ])
aB                  # A {} block, from [{ to ]}
ap                  # A paragraph including white space (p: paragraph)
ip                  # Inside a paragraph, without white space
i)                  # Inside parentheses
a)                  # Parentheses, including the parentheses
i]                  # Inside square brackets
a]                  # Square brackets, including the brackets
i}                  # Inside braces
a}                  # Braces, including the braces
i'                  # Inside single quotes
a'                  # Single quotes, including the quotes
i"                  # Inside double quotes
a"                  # Double quotes, including the quotes
a`                  # A backtick string
i`                  # Inside a backtick string
a>                  # A <> block
i>                  # Inside a <> block
at                  # A tag block, e.g. from <aaa> to </aaa> (t: tag)
it                  # Inside a tag block, e.g. from <aaa> to </aaa>
2i)                 # Inside the second level of surrounding parentheses
2a)                 # The second level of surrounding parentheses, including them
[N]f)               # Move to the [count]th ) on the line
[N]t)               # Move to just before the [count]th ) on the line
```

Editing paired punctuation and the text inside it is very useful when programming. It can be summarized as:

```bash
ci', ci", ci(, ci[, ci{, ci<                # Change the text inside these paired punctuation marks
ca', ca", ca(, ca[, ca{, ca<                # Change the text inside these paired punctuation marks, including the marks
di', di", di(, dib, di[, di{, diB, di<       # Delete the text inside these paired punctuation marks
da', da", da(, dab, da[, da{, daB, da<       # Delete the text inside these paired punctuation marks, including the marks
yi', yi", yi(, yi[, yi{, yi<                # Yank the text inside these paired punctuation marks
ya', ya", ya(, ya[, ya{, ya<                # Yank the text inside these paired punctuation marks, including the marks
vi', vi", vi(, vi[, vi{, vi<                # Select the text inside these paired punctuation marks
va', va", va(, va[, va{, va<                # Select the text inside these paired punctuation marks, including the marks
```

[↑ Back to contents](#table-of-contents)


## Move text

Format of the move command:

```bash
:[range]m[ove]{address}
```

Parameters:

- [range]: the range of lines to move.
- {address}: the target position of the move. Both parameters can be omitted.

For example:

```bash
:m+1                # Move down 1 line
:m-2                # Move up 1 line
:8,10m2             # Move lines 8 to 10 of the current file to below line 2
```

[↑ Back to contents](#table-of-contents)


## Text formatting

```bash
[N]>>                     # Shift [count] lines one 'shiftwidth' to the right
[N]<<                     # Shift [count] lines one 'shiftwidth' to the left
:ce[nter]                 # Center the current line
:le[ft]                   # Left-align the current line
:ri[ght]                  # Right-align the current line
:[range]ce[nter] [width]  # Center the lines in [range] within [width] columns
:[range]le[ft] [indent]   # Left-align the lines in [range] with an indent of [indent]
:[range]ri[ght] [width]   # Right-align the lines in [range] at [width] columns
gq                        # Reformat selected text, i.e. break lines that are too long
gqq                       # Reformat the current line
[N]gqq                    # Reformat [count] lines
gqap                      # Reformat the current paragraph
[N]gqap                   # Reformat [count] paragraphs
[N]gqj                    # Reformat the current line and the [count] lines below it
gqG                       # Reformat from the cursor to the end of the file
J                         # Join two lines with a space in between
[N]J                      # Join [count] lines with spaces in between (at least two lines)
{visual}J                 # In Visual mode: join the selected lines
gJ (g Shift+j)            # Join lines without inserting or removing spaces
==                        # Auto-indent the current line. Use gg=G to auto-indent the whole file
```

[↑ Back to contents](#table-of-contents)


## Copy and paste

Format of the copy command:

```bash
:[range]co[py]{address}
```

Parameters:

- [range]: the range of lines to copy. copy can be abbreviated to :co or :t.
- {address}: the destination of the copy. Both parameters can be omitted, which means the current line.

For example:

```bash
:3copy.             # Copy line 3 of the file to below the current line (. is the current line)
:3,5t.              # Copy lines 3 to 5 to below the current line
:t5                 # Copy the current line to below line 5
:t.                 # Copy the current line to below itself, same as yyp in Normal mode
:t$                 # Copy the current line to the end of the file
:'<,'>t0            # Copy the highlighted lines to the start of the file
```

Common copy and paste commands:

```bash
p                   # Paste after the cursor (p: paste)
P                   # Paste before the cursor
y                   # Yank the highlighted text
y0                  # Yank from the cursor to the start of the line
y$                  # Yank from the cursor to the end of the line
yy                  # Yank the current line
Y                   # Yank the current line, same as yy
yiw                 # Yank the current word
y[N]w               # Yank [count] words
yis                 # Yank the current sentence (ys is not valid, s is not a motion)
[N]yy               # Yank [count] lines
ygg                 # Yank all lines above the cursor
y1G                 # Yank all lines above the cursor, same as above
yG                  # Yank all lines below the cursor
yypVr{char}         # Duplicate the line and replace every character of the copy with {char}, e.g. yypVr- makes a separator line
:[range]y           # Yank a range, e.g. :20,30y yanks lines 20 to 30, :10y yanks line 10
:[range]d           # Delete a range, e.g. :20,30d deletes lines 20 to 30, :10d deletes line 10
"_[cmd]             # Delete with [cmd] without copying into a register, e.g. "_dd (keeps registers clean)
"*[cmd]             # Yank to the system clipboard with [cmd], e.g. "*yy (needs a Vim with +clipboard)
```

[↑ Back to contents](#table-of-contents)


## Undo and redo

```bash
[N]u                # Undo [count] changes (u: undo)
U                   # Undo all latest changes on one line. This command takes no count
Ctrl+r              # Redo, i.e. undo an undo (r: redo)
:earlier {N}s       # Go back to the file as it was N seconds ago. s can be m (minutes), h (hours) or d (days)
:later {N}s         # Go forward N seconds. s can be m (minutes), h (hours) or d (days)
```

[↑ Back to contents](#table-of-contents)


## Search and replace

### Search commands

Search commands in Normal mode (note: <Esc> aborts most commands).

```bash
/pattern            # Search forward for pattern from the cursor
?pattern            # Search backward for pattern from the cursor
n                   # Repeat the last search in the same direction
N                   # Repeat the last search in the opposite direction
%                   # Jump to the matching bracket () {} []. Move the cursor onto a bracket first
*                   # Search forward for the word under the cursor
#                   # Search backward for the word under the cursor
f{char}             # Search forward in the line for {char}; [N]f{char} finds the [count]th one (f: find)
F{char}             # Search backward in the line for {char}
t{char}             # Forward in the line, up to just before {char} (t: till)
T{char}             # Backward in the line, up to just before {char}
;                   # Repeat the last f/F/t/T search
,                   # Repeat the last f/F/t/T search in the opposite direction
tx                  # Up to just before the character x on the current line
fx                  # To the character x on the current line
<Esc>               # Abort the search, e.g. after starting an f command when you wanted F
```


### The substitute command

Format of the substitute command in Normal mode:

```bash
:[range]s[ubstitute]/{pattern}/{string}/[flags]
```

Parameters:

- {pattern}: the text to be replaced. It can be a regular expression.
- {string}: pattern is replaced with string.
- [range]: takes one of the following values.

| [range] | Meaning |
| :--------: | ----------------------------------------------------- |
| none | The current line (default) |
| . | The current line |
| N | Line N |
| $ | The last line |
| 'a | The line of mark a (set with ma beforehand) |
| $-1 | The second to last line. Add or subtract a number from a line to get another line |
| 1,10 | Lines 1 to 10 |
| 1,$ | First line to last line |
| 1,. | First line to current line |
| .,$ | Current line to last line |
| 'a,'b | From the line of mark a to the line of mark b (set with ma and mb beforehand) |
| % | All lines (same as 1,$) |
| ?str? | Search upward from the current position for the first line containing str (str can be a regular expression) |
| /str/ | Search downward from the current position for the first line containing str (str can be a regular expression) |

**Note:** all of the range forms above can be combined with + and - to set a relative offset.

- [flags] takes one of the following values:

| [flags] | Meaning |
| :---------: | --------------------------------------- |
| g | Replace all matches in the specified range (g: global) |
| c | Ask for confirmation before each replacement (c: confirm) |
| e | Ignore errors during execution (e: error) |
| i | Ignore case (i: ignore) |
| none | Replace only the first match in each line of the range |

For example:

```bash
g&                        # Repeat the last :substitute with the same flags on all lines
:s/old/new/               # Replace the first old in the current line with new
:s/old/new/g              # Replace every old in the current line with new
:s/old/\U&/               # Replace old in the current line with uppercase OLD
:N,Ms/old/new/g           # Replace every old with new in lines N to M
:%s/old/new/g             # Replace every old with new in the whole file
:%s/old/new/gc            # Replace every old with new in the whole file, asking before each match
:%s/^/xxx/g               # Insert xxx at the start of every line. ^ is the start of the line, handy for commenting
:%s/^./# &                # Add a comment at the start of every non-blank line. & is the matched character
:%s/$/xxx/g               # Insert xxx at the end of every line. $ is the end of the line
:%s/hello/&, world/       # Replace hello with hello, world
:%s/.*/(&)/               # Wrap every line in ()
:%s/\s\+$//e              # Delete trailing white space from every line
:%s/1\\2\/3/123/g         # Replace "1\2/3" with "123". Special characters are escaped with a backslash
:%s/\r//g                 # Delete DOS carriage returns (^M)
:%s/pattern//gn           # Count the matches of a pattern
:g/^$/,/./-j              # Collapse multiple blank lines into one
:%s/\n/\r\r/              # Insert a blank line after every line
:%s/^\s*$\n//g            # Delete all blank lines
:%s/^M$//g                # Delete visible ^M characters (operating system line ending issue)
:%s/_\(\w\)/\u\1/g        # Turn snake_case into camelCase
:%s/^\(\w\)/\L\1/g        # Lowercase the first letter of every line
:h[elp] s[ubstitute]      # Help for the substitute command
```


### The global command

> There is a more flexible way than substituting: the global command. It executes a specified Ex command on each line matching a pattern, which is extremely efficient for repetitive work. Its format is:

```bash
:[range]g[lobal][!]/{pattern}/[cmd]
```

Parameters:

- [range]: the range to operate on. The default range of the global command is the whole file (%). See the [range] values above.
- [!]: reverses the behavior of the global command, so that cmd is executed on lines that do not match the pattern.
- {pattern}: the pattern to match. If left empty, Vim uses the current (last used) search pattern.
- [cmd]: any Ex command except :global. The default is :print, abbreviated :p.

For example:

```bash
:g/pattern                  # Print all lines containing pattern and move the cursor to the last match
:g/pattern/p                # Print all lines containing pattern
:g/\<pattern\>/p            # Print all lines containing the whole word pattern
:g!/pattern/nu              # Print all lines not containing pattern, with line numbers
:v/pattern/d                # Delete all lines that do not contain pattern
:g/.*/m0                    # Reverse all lines: .* matches every line and m0 moves each line to below line 0
:g/^/t.                     # Duplicate every line (:t and :copy are copy commands)
:g/^/+1 d                   # Delete the even lines
:g/^/d|m.                   # Delete the odd lines
:g/^$/d                     # Delete all blank lines
:g/^\s*$/d                  # Delete all blank lines
:v/./d                      # Delete all blank lines. . matches any single character except the line break
:g/pattern/d_               # Delete many matching lines without copying them into a register, by using the black hole register _
:N,Mg/pattern/p             # Print lines N to M that contain pattern
:%g/^ xyz/normal dd         # Run the Normal mode command dd on every line starting with a space followed by xyz
:g/.\n\n\@!/norm o          # Add a blank line after every non-blank line; runs of blank lines stay collapsed to one
:h[elp] :g[lobal]           # Help for the global command
```

Additional notes:

- substitute and global look alike, as both search for a pattern, but substitute replaces the match while global runs another command.
- The global command works in two passes: first it scans all lines in [range] and marks the lines matching {pattern}; then it executes [cmd] on each marked line in turn. If a marked line was deleted, moved or merged by the command run on an earlier line, its mark disappears and the command is not executed on it. See the odd and even line deletion examples above.


### Regex replacement

> Advanced search and replace requires regular expressions. See the help of the pattern command below for details.

```bash
:h[elp] pattern    # More information about regular expressions
```

> **Note: the following are not Vim commands, they only describe regular expressions.**

```bash
                   # ---------------- Character classes ----------------
[a-z]              # Any one of the characters listed in the brackets, e.g. any letter from a to z
[^a-z]             # Any single character except the ones in the brackets
.                  # Same as [^\n]: any single character except a line break (\n)
\l                 # Same as [a-z]: any lowercase letter
\L                 # Same as [^a-z]: any character except a lowercase letter
\u                 # Same as [A-Z]: any uppercase letter
\U                 # Same as [^A-Z]: any character except an uppercase letter
\w                 # Same as [0-9A-Za-z_]: any word character
\W                 # Same as [^0-9A-Za-z_]: any character except a word character
\d                 # Same as [0-9]: any digit
\D                 # Same as [^0-9]: any character except a digit
\x                 # Same as [0-9A-Fa-f]: any hexadecimal digit
\X                 # Same as [^0-9A-Fa-f]: any character except a hexadecimal digit
                   # ---------------- Multipliers ----------------------
*                  # 0 or more of the previous character
\+                 # 1 or more of the previous character
\?                 # 0 or 1 of the previous character
\{N,M}             # N to M of the previous character: at least N and at most M (inclusive, M included)
\{N}               # Exactly N of the previous character
\{N,}              # At least N of the previous character
\{,M}              # 0 to M of the previous character (at most M)
                   # ---------------- Anchors ----------------------------
^                  # Start of the line
$                  # End of the line
\<                 # Start of a word
\>                 # End of a word
                   # ---------------- Non-printable characters ------------
\n                 # In a pattern: end of line. In the replacement string \n inserts a NUL
\r                 # In a pattern: a <CR>. In the replacement string \r inserts a line break
\t                 # A tab
\s                 # Any white space character: space, tab, form feed, etc.
\S                 # Any character except white space
                   # ---------------- Groups -----------------------------
\(...\)            # A group. The matched text is saved for later reference; use \1 to \9 to refer to it. In the default magic mode, bare () are literal parentheses
```


### Magic mode

```bash
:h[elp] /magic     # More help for the magic mode
```

Vim regular expressions have four levels of magic.

- magic: used with the \m prefix. After it, the pattern is interpreted with the 'magic' option. The characters ^, $, ., * and [] have a special meaning, while +, ?, () and {} are taken literally. magic is the default, so the \m prefix can be omitted.
- nomagic: used with the \M prefix. After it, the pattern is interpreted with the 'nomagic' option. All special characters except ^ and $ are taken as normal text.
- very magic: used with the \v prefix. After it, all characters except '0'-'9', 'a'-'z', 'A'-'Z' and '_' have a special meaning.
- very nomagic: used with the \V prefix. After it, only the backslash (\) has a special meaning.

The levels differ in which special characters need to be escaped with a backslash (\). For example, the asterisk (*) is a special modifier in magic and very magic mode, but an ordinary character in nomagic and very nomagic mode, where it has to be written as "\*" to get its special meaning back.

[↑ Back to contents](#table-of-contents)


## Visual mode

> Vim Visual mode lets you select a region of text and operate on it: **yank y, cut d, delete d, replace r or change case**.

```bash
v                   # Switch to character-wise Visual mode (v: visual)
V                   # Switch to line-wise Visual mode
Ctrl+v              # Switch to block-wise Visual mode
V>                  # Indent the selected lines to the right
V<                  # Indent the selected lines to the left
v0                  # Select from the cursor to the start of the line
v$                  # Select from the cursor to the end of the line
viw                 # Select the current word
vib                 # Select inside parentheses
vi)                 # Select inside parentheses
vi]                 # Select inside square brackets
viB                 # Select inside braces
vi}                 # Select inside braces
vis                 # Select inside the sentence
vab                 # Select inside parentheses, including the parentheses
va)                 # Select inside parentheses, including the parentheses
va]                 # Select inside square brackets, including the brackets
vaB                 # Select inside braces, including the braces
va}                 # Select inside braces, including the braces
v[N]wd              # Delete (cut) [count] selected words
v[N]wc              # Change [count] highlighted words and enter insert mode
v[N]w~              # Toggle the case of [count] highlighted words
{visual}o           # Jump to the other end of the selection (o: other end)
{visual}O           # Jump to the other end of the block selection
{visual}u           # Make the selected text lowercase
{visual}U           # Make the selected text uppercase
gv                  # Reselect the last selection
g Ctrl+G            # Show statistics of the selected area
ggVG                # Select the whole file
<Esc>               # Exit Visual mode with <Esc>
```

[↑ Back to contents](#table-of-contents)


## Comment commands

```bash
Ctrl+v              # Multi-line comment, step 1: press Ctrl+v to enter block-wise Visual mode, then j or k to select the lines
I                   # Multi-line comment, step 2: press I (capital i) and type the comment character, e.g. # or //
<Esc>               # Multi-line comment, step 3: press <Esc> and all selected lines are commented

Ctrl+v              # Uncomment, step 1: press Ctrl+v, then l to select as many columns as the comment marker has characters (2 for //)
j or k              # Uncomment, step 2: press j or k to extend the selection over the comment markers
d                   # Uncomment, step 3: press d to delete the comment markers
```

Advanced commenting:

```bash
:N,M s/^/ comment /g        # Add a comment at the start of lines N to M (note the leading colon)
:N,M s/^ comment //g        # Remove the comment at the start of lines N to M

:3,5 s/^/#/g                # Comment lines 3 to 5
:3,5 s/^#//g                # Uncomment lines 3 to 5

:1,$ s/^/#/g                # Comment the whole document
:1,$ s/^#//g                # Uncomment the whole document

:%s/^/#/g                   # Comment the whole document, this is faster
:%s/^#//g                   # Uncomment the whole document
```

[↑ Back to contents](#table-of-contents)


## Open files

```bash
vim [options]             # Start Vim with an empty buffer
vim [options] {file} ..   # Start Vim and edit one or more files
vim [options] -           # Read the file from stdin
vim [options] -t {tag}    # Edit the file associated with {tag}
vim [options] -q [fname]  # Start in quickfix mode and show the first error. options are listed below

vim .                     # Open the file explorer for the current directory and edit a selected file
vim {file}                # Open or create a file, with the cursor on the first line
vim + {file}              # Open the file with the cursor on the last line
vim +[N] {file}           # Open the file with the cursor on line N
vim -b {file}             # Open the file in binary mode, in which special characters such as ^M are shown
vim -v {file}             # Start Ex in Vi mode. Only makes a difference when the executable is called ex or gvim
vim -e {file}             # Start in Ex mode
vim -r {file}             # Recover a file after Vim crashed
vim -R {file}             # Open the file read-only, but :wq! can still be used to write
vim -M {file}             # Open the file with modifications disabled: :wq! cannot be used to write
vim -x {file}             # Open the file encrypted
vim -p {files}            # Open multiple files, each in its own tab page
vim -o {files}            # Open multiple files in horizontally split windows
vim -O {files}            # Open multiple files in vertically split windows
vim -c cmd {file}         # Execute the command cmd after the file is read, e.g. vim file.txt -c "e ++enc=UTF-8" opens file.txt with the given encoding
vim +{cmd} {file}         # Execute the command cmd after opening the file
vim +/string {file}       # Open the file and place the cursor on the first match of string
vim -d {file1} {file2}    # Open file1 and file2 and show the differences between them
```

[↑ Back to contents](#table-of-contents)


## Save and exit

```bash
:w                  # Write the file, which updates its time stamp
:w[rite] {file}     # Write the file under the name {file}
:w !sudo tee %      # Write the file with super user privileges. Also: :w !sudo tee % > /dev/null
:wa                 # Write all changed files
:wa[ll]             # Write all changed files
:wqa[ll]            # Write all changed files and exit
:[N]wn[ext]         # Write the current file and edit the [N]th next file
:[N]wp[revious]     # Write the current file and edit the [N]th previous file
:q                  # Close the window and quit (q: quit)
:q[uit]             # Close the window and quit
:q!                 # Quit without writing the file
:qa[ll]             # Quit all windows (fails if there are unsaved changes)
:qa[ll]!            # Quit all windows without writing, also when modified buffers are listed
:x                  # Write the file only if it was changed and quit (so the time stamp is not updated)
ZZ                  # Write the file if it was changed and close the window, same as :x
ZQ                  # Close the window without writing, same as :q!
```

[↑ Back to contents](#table-of-contents)


## File comparison

> Vim diff mode relies on the diff command, so make sure diff is available on the system.

```bash
vimdiff lfile rfile       # Compare two files in vertically split windows
vim -d lfile rfile       # Compare two files in vertically split windows
vim -d -o lfile rfile    # Compare two files in horizontally split windows

:diffs[plit] {file}       # Split the window and load {file} to compare it with the current file
:vert diffs {file}        # Same, but with a vertical split
:difft[his]               # Add the current file to the set of diffed files
:diffp[atch] {patchfile}  # Apply {patchfile} to the current file and open the result to compare

:diffu[pdate]             # Update the diff after changes were made
:diffu[pdate]!            # Update the diff for all buffers

:[range]diffpu[t]         # Copy the lines in [range] of the current file to the other file
:[range]diffg[et]         # Copy the lines in [range] of the other file into the current file

]c                        # Jump to the next difference
[c                        # Jump to the previous difference

:diffo[ff]                # Remove the current file from diff mode
:diffo[ff]!               # Remove all files in the current window from diff mode
:qa[ll]                   # Quit all windows (fails if there are unsaved changes)
:wa[ll]                   # Write all files
:wqa[ll]                  # Write all files and quit after merging
```

[↑ Back to contents](#table-of-contents)


## File operations

```bash
:e[dit] {file}      # Open a file for editing by absolute or relative path. Tab completes the path
:e[dit] .           # Open the file explorer for the current directory and edit a selected file
:e[dit]             # Reload the current file
:e[dit]!            # Reload the current file, discarding changes
:E[xplore]          # Open the file explorer for the directory of the current buffer
:sav[eas] {file}    # Save the current file as {file}
:o {file}           # Open another file in the current window (o: open)
:r {file}           # Read {file} and insert its content below the cursor
:r !dir             # Capture the output of the dir command and insert it below the cursor
:on[ly]             # Close all windows except the current one, same as Ctrl+W o
:clo[se]            # Close the current window, same as Ctrl+W c
:cd {path}          # Change the Vim current directory to {path}
:cd -               # Go back to the previous current directory
:pwd                # Print the current directory
:n[ew] {file}       # Open a new window to edit a new file {file}
:[N]new             # Split horizontally and open a new window of height N to edit a new file
:ene[w]             # Edit a new empty file in the current window
:[N]vne[w]          # Split vertically and open a new window of width N to edit a new file
:tabnew             # Edit a new file in a new tab page
:fin[d] {file}      # Find {file} in 'path' and edit it
:f[ile]             # Print the current file name and the cursor position
:f[ile] {name}      # Set the current file name to {name}
:files              # List the buffers
```

[↑ Back to contents](#table-of-contents)


## Buffers

> A buffer is a block of memory used to hold the text of a file being edited. When the buffer is written, the text is written back to the file. Switching between buffers lets you edit several files at once.

```bash
:ls                 # List the buffers
:files              # List the buffers, same as above
:buffers            # List the buffers, same as above
:ls [flags]         # List only the buffers in the given state. [flags] is a combination of the flags in the table below

:ba[ll]             # Open one window for each buffer in the buffer list
:bad[d] {name}      # Add file {name} to the buffer list without loading it
:b[uffer] [N]       # Edit buffer N
:b[uffer] {name}    # Edit the buffer for {name}
:sb[uffer] [N]      # Split horizontally and edit buffer N (use :vert sbuffer for a vertical split)
:sb[uffer] {name}   # Split horizontally and edit the buffer for {name} (use :vert sbuffer for a vertical split)

:bn[ext] [N]        # Go to the [N]th next buffer (the next one if N is omitted)
:bN[ext] [N]        # Go to the [N]th previous buffer (the previous one if N is omitted)
:sbn[ext] [N]       # Split horizontally and go to the [N]th next buffer
:sbN[ext] [N]       # Split horizontally and go to the [N]th previous buffer
:bp[revious] [N]    # Go to the [N]th previous buffer
:sbp[revious] [N]   # Split horizontally and go to the [N]th previous buffer

:br[ewind]          # Go to the first buffer
:bf[irst]           # Go to the first buffer, same as :brewind
:sbr[ewind]         # Split horizontally and go to the first buffer
:sbf[irst]          # Split horizontally and go to the first buffer, same as :sbrewind
:bl[ast]            # Go to the last buffer
:sbl[ast]           # Split horizontally and go to the last buffer

:bm[odified] [N]    # Go to the [N]th next modified buffer
:sbm[odified] [N]   # Split horizontally and go to the [N]th next modified buffer

:bd[elete] [N]      # Delete buffer N (the current buffer if N is omitted)
:bdelete[!] {name}  # Delete the buffer for {name} (! forces it), same as :bdelete [N]
:N,Mbdelete         # Delete the buffers N to M, e.g. :3,5bdelete deletes buffers 3 to 5
:bun[load][!] [N]   # Unload buffer N (! forces it)
N Ctrl+^            # Go to buffer N: type the buffer number, then press Ctrl+^
```

The status indicators shown in the buffer list are:

| Status | Meaning |
| :------: | --------------------------------------------------------------|
| + | modified buffer |
| - | buffer with 'modifiable' off |
| = | readonly buffer |
| a | active buffer, displayed in the window |
| u | unlisted buffer (overrides the "!") |
| h | hidden buffer: loaded but not displayed in a window |
| x | buffer with a read error |
| % | current buffer |
| # | alternate buffer |
| R | terminal buffer with a running job |
| F | terminal buffer with a finished job |
| ? | terminal buffer without a job: `:terminal NONE` |
| t | show time last used and sort buffers |

[↑ Back to contents](#table-of-contents)


## Split windows

> The split window commands start with Ctrl+W. Ctrl is the control key and W stands for Window.

```bash
:sp[lit] {file}     # Split horizontally and open {file} in the new window
:[N]sp[lit]         # Split horizontally. N is the height of the new window in lines
:[N]new             # Split horizontally and open a new window of height N to edit a new file
:[N]sv[iew] {file}  # Same as :split, but the new window is read-only
:[N]sf[ind] {file}  # Split horizontally, find {file} in 'path' and edit it
Ctrl+W s            # Split the current window horizontally (s: split)
Ctrl+W f            # Split and open a new window for the file named under the cursor

:vs[plit] {file}    # Split vertically and open {file} in the new window (vs: vertical split)
:[N]vsp[lit]        # Split vertically. N is the width of the new window in columns
:[N]vne[w]          # Split vertically and open a new window
Ctrl+W v            # Split the current window vertically (v: vertical split)

Ctrl+W c            # Close the current window without closing the last one, same as :clo[se]
Ctrl+W o            # Close all other windows and keep only the current one, same as :on[ly]
Ctrl+W q            # Quit the current window, and quit Vim if it is the last one, same as :q[uit]

Ctrl+W h            # Jump to the window on the left (h is on the left)
Ctrl+W j            # Jump to the window below
Ctrl+W k            # Jump to the window above
Ctrl+W l            # Jump to the window on the right
Ctrl+W H            # Move the current window to the far left
Ctrl+W J            # Move the current window to the bottom
Ctrl+W K            # Move the current window to the top
Ctrl+W L            # Move the current window to the far right
Ctrl+W w            # Cycle to the next window
Ctrl+W W            # Cycle to the previous window
Ctrl+W p            # Go to the previous (last accessed) window
Ctrl+W r            # Rotate windows (r: reverse)
Ctrl+W T            # Move the current window to a new tab page
Ctrl+W t            # Jump to the top window
Ctrl+W b            # Jump to the bottom window
Ctrl+W P            # Jump to the preview window
Ctrl+W z            # Close the preview window

Ctrl+W =                     # Make all windows the same width and height
Ctrl+W _                     # Set the height of the current window to the maximum
Ctrl+W |                     # Set the width of the current window to the maximum
Ctrl+W +                     # Increase the height of the current window, a count can be given
Ctrl+W -                     # Decrease the height of the current window, a count can be given
Ctrl+W <                     # Decrease the width of the current window, a count can be given
Ctrl+W >                     # Increase the width of the current window, a count can be given
:res[ize] <N>                # Set the height of the current window to N lines
:res[ize] +<N>               # Increase the height of the current window by N lines
:res[ize] -<N>               # Decrease the height of the current window by N lines
:vert[ical] res[ize] <N>     # Set the width of the current window to N columns
:vert[ical] res[ize] +<N>    # Increase the width of the current window by N columns
:vert[ical] res[ize] -<N>    # Decrease the width of the current window by N columns
```

[↑ Back to contents](#table-of-contents)


## Tab pages

```bash
:tabs               # List the tab pages and the windows they contain
:tabnew {file}      # Edit a new file {file} in a new tab page
:tabe[dit] {file}   # Open and edit {file} in a new tab page
:tabf[ind] {file}   # Find {file} in 'path' and open it in a new tab page. Only one file can be opened
:tab split          # Open the file of the current window in a new tab page
:tab ball           # Open a tab page for each buffer
:tab drop {file}    # Go to the window holding {file} if it is already open, otherwise open it in a new tab page

:tabc[lose]         # Close the current tab page
:tabo[nly]          # Close all other tab pages

:tabn N             # Go to tab page N, e.g. :tabn 3 goes to the third tab page
:tabm[ove] N        # Move the current tab page to after tab page N. Tab pages are numbered from 0
:tabm[ove] +N       # Move the current tab page N places to the right
:tabm[ove] -N       # Move the current tab page N places to the left
:tabr[ewind]        # Go to the first tab page, same as :tabfirst
:tabfir[st]         # Go to the first tab page
:tabl[ast]          # Go to the last tab page
:tabn[ext]          # Go to the next tab page, same as gt
:tabp[revious]      # Go to the previous tab page, same as gT
gt                  # Go to the next tab page
gT                  # Go to the previous tab page
[N]gt               # Go to tab page N, e.g. 2gt goes to the second tab page
:tabd[o] {cmd}      # Run {cmd} in each tab page, e.g. :tabdo %s/food/drink/g replaces in all files at once
:tab help           # Open the help in a new tab page
:h tabpage          # Help for tab pages
```

[↑ Back to contents](#table-of-contents)


## Vim marks

> Marks allow quick navigation within and between files.

```bash
m{mark}              # Set mark {mark} at the cursor position
:marks               # List all marks
:marks {mark}        # List the mark {mark}
`{mark}              # Jump to the exact position of mark {mark}. Note: this is the backtick character
'{mark}              # Jump to the start of the line of mark {mark}. Note: this is the single quote character
:delm[arks] {mark}   # Delete the specified marks. Several marks can be given
:delm[arks]!         # Delete all marks of the current buffer, except A-Z and 0-9
:h marks             # Help for marks
```

For example:

```bash
:marks              # List all marks
m{a-zA-Z}           # Set a mark: lowercase marks are file marks, uppercase marks are global marks
ma                  # Save the current position in mark a
:marks a            # Show the details of mark a
'a                  # Jump to the line of mark a
`a                  # Jump to the position of mark a
``                  # Jump back to the position of the last jump
''                  # Jump back to the line of the last jump
`.                  # Jump to the position of the last change
'.                  # Jump to the line of the last change
'A                  # Jump to the global mark A
['                  # Jump to the previous mark
]'                  # Jump to the next mark
'<                  # Jump to the start of the last Visual mode selection
'>                  # Jump to the end of the last Visual mode selection
:delm a b           # Delete marks a and b
:delmarks p-z       # Delete marks p to z
```

[↑ Back to contents](#table-of-contents)


## File explorer

> Since Vim 7.0 the Netrw plugin is built in and provides a file explorer. Compared to the third-party NERDTree plugin it is faster, lighter and simpler.

```bash
:[N]E[xplore][!] [dir]    # Open the file explorer in the current window
:[N]Hex[plore][!] [dir]   # Open the file explorer in a horizontally split window
:[N]Lex[plore][!] [dir]   # Open the file explorer in a window on the left
:[N]Sex[plore][!] [dir]   # Open the file explorer in a horizontally split window
:[N]Vex[plore][!] [dir]   # Open the file explorer in a vertically split window
:Tex[plore] [dir]         # Open the file explorer in a new tab page
:Rex[plore]               # Return to the file explorer
:Nexplore                 # Locate the next matching file
:Pexplore                 # Locate the previous matching file
:h[elp] netrw             # More help for the Netrw plugin
```

[↑ Back to contents](#table-of-contents)


## Spell check

```bash
:set spell          # Turn on spell checking
:set nospell        # Turn off spell checking
]s                  # Jump to the next misspelled word
[s                  # Jump to the previous misspelled word
zg                  # Add the word under the cursor to 'spellfile'
zug                 # Undo the last zg
z=                  # Show spelling suggestions for the word under the cursor
```

[↑ Back to contents](#table-of-contents)


## Code folding

```bash
:h[elp] z           # Help for folds
zf{motion}          # Create a fold manually (f: fold)
:{range}fold        # Define a fold over the lines in {range}
zf                  # Create a fold
zF                  # Create a fold for N lines
za                  # Toggle the fold under the cursor
zA                  # Toggle the fold under the cursor recursively
zi                  # Toggle 'foldenable' (i: invert)
zc                  # Close the fold under the cursor (c: close)
zC                  # Close all folds under the cursor (C: Close)
zj                  # Move down to the start of the next fold
zk                  # Move up to the end of the previous fold
zd                  # Delete the fold under the cursor (d: delete)
zD                  # Delete all folds under the cursor (D: Delete)
zE                  # Delete all folds in the window
zm                  # Fold one more level: decrement 'foldlevel' (m: more)
zM                  # Close all folds: set 'foldlevel' to 0 and enable folding
zn                  # Fold none: reset 'foldenable' and open all folds (n: none)
zN                  # Fold normal: set 'foldenable' and restore all folds (N: Normal)
zr                  # Reduce folding one level: increment 'foldlevel' (r: reduce)
zR                  # Open all folds: set 'foldlevel' to the maximum
zo                  # Open the fold under the cursor (o: open)
zO                  # Open all folds under the cursor (O: Open)
```

[↑ Back to contents](#table-of-contents)


## File encryption and decryption

```bash
vim -x {file}       # Encrypt a file: enter the key twice. Note: the file must be written, even if unchanged, otherwise the key is not set
:X                  # Encrypt a file: enter the key twice in command-line mode. Note: the file must be written, even if unchanged
:set key={password} # Encrypt a file with the given key. Note: the file must be written, even if unchanged

:X                  # Decrypt: press <Enter> without typing a key to set an empty key. Note: the file must be written, even if unchanged
:set key=           # Decrypt by setting an empty key. Note: the file must be written, even if unchanged
```

When an encrypted file is opened, the key is asked for at the bottom left of the screen. Without the correct key, the file is shown as garbled text.

[↑ Back to contents](#table-of-contents)


## Macro recording

> A macro records and plays back a series of Vim commands. Macros can save a lot of repetitive work.

```bash
q{0-9a-zA-Z"}       # Start recording a macro named {0-9a-zA-Z"}, e.g. qa records a macro named a
q                   # Stop recording
@{0-9a-z".=*+}      # Play the macro named {0-9a-z".=*+}, e.g. @a plays the macro named a
@@                  # Play the last macro played
@:                  # Repeat the last Ex (colon) command
```

**Macro example:** add a Tab at the start of each of the following lines to indent them.

```
set nu
set tabstop=4
set shiftwidth=4
set softtabstop=4
set autoindent
set wrap
syntax on
```

### Record a macro

1. Move the cursor to the first line.
2. In Normal mode, press q followed by a letter to start recording, e.g. qa records the macro as a.
3. Press I to insert at the start of the line, type Tab and press <Esc> to return to Normal mode.
4. Press j to move the cursor to the next line.
5. Press q to stop recording.

### Use a macro

1. Play the macro a recorded above by pressing @a.
2. In Normal mode, move the cursor to the second line and press @a to run macro a again.
3. Press N@a to run the macro N times, e.g. move the cursor to line 3 and press 5@a to run macro a on the remaining 5 lines.

With the two operations above, **recording and using a macro**, a Tab has been added at the start of every line!

[↑ Back to contents](#table-of-contents)


## Other commands

```bash
ga                  # Print the ASCII or Unicode value of the character under the cursor
g8                  # Print the UTF-8 bytes of the character under the cursor
gi                  # Go to the position where Insert mode was last inserted and enter Insert mode
gH                  # Start Select mode linewise
K                   # Look up the keyword under the cursor with 'keywordprg'
Ctrl+G              # Print the name of the file being edited and the cursor position
g Ctrl+G            # Show the byte, word and line count of the file, also works in Visual mode
Ctrl+PgUp           # Go to the previous tab page. Works in GVim, some terminals need the matching key code
Ctrl+PgDown         # Go to the next tab page. Works in GVim, some terminals need the matching key code
Ctrl+R Ctrl+W       # In command-line mode: insert the word under the cursor
Ctrl+Insert         # Copy to the system clipboard (GVim)
Shift+Insert        # Paste from the system clipboard (GVim)
Ctrl+X Ctrl+E       # In Insert mode: scroll the window up
Ctrl+X Ctrl+Y       # In Insert mode: scroll the window down
:.!date             # Insert the current date in the current window
:%!xxd              # Start editing in binary mode
:%!xxd -r           # Save the binary edit
:r !curl -sL {URL}  # Read the contents of {URL} and insert them below the cursor
:v/./,/./-j         # Compress blank lines
:Man bash           # View man pages in Vim. First run :runtime! ftplugin/man.vim to enable it
/fred\|joe          # Search for fred or joe
/\<\d\d\d\d\>       # Search for exactly four digits
/^\n\{3}            # Search for three consecutive empty lines
```

[↑ Back to contents](#table-of-contents)


## Command history

Format of the history command:

```bash
:his[tory] [{name}] [{first}][, [{last}]]
```

Parameters:

- {name}: the type of history to show.
- {first}: the first entry to list. Defaults to the first entry.
- {last}: the last entry to list. Defaults to the last entry.

In command-line mode:

```bash
:his[tory]                # Print the command-line history
:his[tory] all            # Print all histories
:history c 1,5            # List entries 1 to 5 of the command-line history
:history /                # Print the search history
:call histdel("cmd")      # Delete the command-line history
:help :history            # Help for the :history command
```

In Normal mode:

```bash
q/                        # Open the command-line window on the search history
q?                        # Open the command-line window on the search history, searching backward
q:                        # Open the command-line window on the command history
```

[↑ Back to contents](#table-of-contents)


## Registers

> Registers are places where Vim stores text temporarily. Vim has many registers, which can be seen as multiple clipboards. Using several registers allows editing multiple files with ease and keeps data safe.

```bash
:reg[isters]              # Print the contents of all registers
:reg[isters] {args}       # Print the contents of the mentioned registers
"{register}               # In Normal mode: use {register} for the next delete, yank or put
Ctrl+r {reg-name}         # In command-line and Insert mode: insert the contents of {reg-name} (no " needed)
```

For example:

```bash
"?yy                # Yank the current line into register ?, where ? stands for a register name such as 0-9 or a-z
"?d3j               # Delete three lines below the cursor into register ?
"?p                 # Put the contents of register ? after the cursor
"?P                 # Put the contents of register ? before the cursor
```

Register types:

| Register name | Reference | Description |
| --------------- | ------------------ | ------------------------------------------------------------------ |
| Unnamed register | "" | The default register. Every copy and change operation (x, s, d, c, y) copies the text to the unnamed register |
| Named registers | "a-"z, "A-"Z | {register} can be any single letter from a-z. Yanking or deleting to "A-"Z appends to the register with the same lowercase letter |
| Yank register | "0 | Only yank (y) copies text to "0. It is kept even when other registers are overwritten by deletes |
| Numbered registers | "1-"9 | Every delete or change (x, s, d, c) of one whole line or more that does not specify a register shifts the previous contents of "1 to "2, "2 to "3, and so on. The contents of "9 are lost |
| Small delete register | "- | Deletes and changes of less than one line that do not specify a register go here |
| Black hole register | "_ | Nothing is written to this register. Deleting with "_ does not touch other registers, and putting from it pastes nothing |
| System clipboard | "+ or "* | Used to exchange text with the GUI and other applications (requires +clipboard) |
| Expression register | "= | The most special register. It stores an expression, which is prompted for in the command line with "=". The result is inserted at the cursor |
| Read-only registers | ":, "., "% | ": is the last executed command line, ". is the last inserted text, "% is the name of the current file |
| Other registers | - | - |

[↑ Back to contents](#table-of-contents)


## Vim config file

> The Vim config file comes in a global and a user version. The user config file takes precedence over the global one.

```bash
:ve[rsion]          # Print the Vim version, and the order and location of the config files that are loaded
:echo $MYVIMRC      # Print the location of the user Vim config file
:edit $MYVIMRC      # Open the user Vim config file
:so[urce] $MYVIMRC  # Reload the config options after the Vim config file was changed. Note that :so % sources the current file instead
:echo $VIM          # Print the location of the global vimrc, stored in the Vim installation directory
:echo $HOME         # Print the location of the user vimrc, stored in the user's home directory
```

Options can be set one at a time in command-line mode (with a leading ":"; not needed in the **[vimrc configuration file](./vimrc)**).

```bash
:se[t][!]                    # Print all options that differ from their default value. [!] puts each option on its own line
:se[t][!] all                # Print all options. [!] puts each option on its own line
:se[t] all&                  # Reset all options to their default value
:se[t] {option}&             # Reset {option} to its default value
:se[t] {option}?             # Show the current value of {option}
:se[t] {option}              # Turn a boolean option on. Options come in three kinds: boolean, number and string
:se[t] no{option}            # Turn a boolean option off
:se[t] {option}!             # Toggle a boolean option
:se[t] inv{option}            # Toggle a boolean option, same as above
:se[t] {option}:{value}      # Set {option} to {value}
:se[t] {option}={value}      # Set {option} to {value}, same as above
:se[t] {option}+={value}     # Add {value} to a number option, or append {value} to a string option
:se[t] {option}-={value}     # Subtract {value} from a number option, or remove {value} from a string option
:se[t] {option}^={value}     # Multiply a number option by {value}, or prepend {value} to a string option
:setl[ocal]                  # Same as :set, but sets the local value of a local option
:setg[lobal]                 # Same as :set, but sets the global value of a local option
:h[elp] se[t]                # Help for the :set command
:map                         # List the :map mappings of the current Vim configuration
:inoremap                    # List the :inoremap mappings of the current Vim configuration
:nnoremap                    # List the :nnoremap mappings of the current Vim configuration
:unm[ap] {lhs}               # Remove the mapping of {lhs}, e.g. :unmap <F10> removes the mapping of F10
:mapclear                    # Remove all mappings. This removes all user-defined and system default mappings, use with care
:mapc[lear]!                 # Remove all mappings in Insert and Command-line mode
:imapc[lear]                 # Remove all mappings in Insert mode
:vmapc[lear]                 # Remove all mappings in Visual and Select mode
:omapc[lear]                 # Remove all mappings in Operator-pending mode
:nmapc[lear]                 # Remove all mappings in Normal mode
:cmapc[lear]                 # Remove all mappings in Command-line mode
:scr[iptnames]               # List the sourced scripts
```

**Format of the mapping command:**

```bash
[prefix]map {lhs} {rhs}      # Map {lhs} to {rhs}. {rhs} is rescanned for mappings, so mapping is recursive
```

Parameters:

- {lhs}: left-hand side, the key sequence to map.
- {rhs}: right-hand side, the keys to be typed instead.
- [prefix]: the mode prefix. It takes the following values.

| Prefix | Modes | Command | Abbreviation |
| :-----: | ---------------------------- | -------------------- | ------------------ |
| none | Normal, Visual, Select and Operator-pending | `:map {lhs} {rhs}` | none |
| n | Normal | `:nmap {lhs} {rhs}` | `:nm {lhs} {rhs}` |
| v | Visual and Select | `:vmap {lhs} {rhs}` | `:vm {lhs} {rhs}` |
| s | Select | `:smap {lhs} {rhs}` | none |
| x | Visual | `:xmap {lhs} {rhs}` | `:xm {lhs} {rhs}` |
| o | Operator-pending | `:omap {lhs} {rhs}` | `:om {lhs} {rhs}` |
| ! | Insert and Command-line | `:map! {lhs} {rhs}` | none |
| i | Insert | `:imap {lhs} {rhs}` | `:im {lhs} {rhs}` |
| l | Insert, Command-line and Lang-Arg | `:lmap {lhs} {rhs}` | `:lm {lhs} {rhs}` |
| c | Command-line | `:cmap {lhs} {rhs}` | `:cm {lhs} {rhs}` |
| nore | non-recursive, combine freely with the prefixes above | `:noremap {lhs} {rhs}` | `:nor {lhs} {rhs}` |
| un | remove the mapping of {lhs} | `:unmap {lhs}` | none |

Special characters that may be shown before {rhs}:

| Special character | Meaning |
| :-----: | ------------------------ |
| * | not remappable |
| & | only script-local mappings are remapped |
| @ | buffer-local mapping |

Special arguments (they must be given after the mapping command and before {lhs}):

| Argument | Description |
| :--------: | ------------------------------------------------------------------------------------ |
| `<buffer>` | The mapping is limited to the current buffer (the file being edited) |
| `<silent>` | The mapped command is not echoed on the command line when the key is typed |
| `<special>` | Use special key notation without side effects, even if the mappings are being moved to another script. Rarely needed |
| `<script>` | The mapping only remaps characters in {rhs} using script-local mappings, i.e. those defined starting with "<SID>" |
| `<expr>` | The argument is evaluated as an expression, and the result is used as the actual {rhs} |
| `<unique>` | Fail if the key is already mapped, when defining a new mapping or abbreviation |

Key names commonly used in mappings:

| Key | Meaning | Combination |
| :------------: | ------------- | --------------------------- |
| `<F1>` - `<F12>` | function keys F1 to F12 | |
| `<k0>` - `<k9>` | keypad 0 to 9 | |
| `<Shift>` | Shift key | `<S-...>` `<s-...>` `<Shift-...>` |
| `<Ctrl>` | Ctrl key | `<C-...>` `<c-...>` `<Ctrl-...>` |
| `<Alt>` | Alt key | `<A-...>` `<a-...>` `<Alt-...>` |
| `<Up>` `<Down>` `<Right>` `<Left>` | arrow keys | |
| `<Esc>` | Esc key | |
| `<Leader>` | the `\` prefix key | |
| `<Tab>` | Tab key | |
| `<CR>` | Enter key | |

Options can be set in bulk in the **[vimrc configuration file](./vimrc)**, for example:

```bash
syntax              # List the defined syntax items
syntax clear        # Clear the defined syntax rules
syntax on           # Enable syntax highlighting
syntax off          # Disable syntax highlighting
set nu              # Show line numbers. Use :set nonu to hide them
set number          # Show line numbers. Use :set nonumber to hide them
set list            # Show tabs and line breaks
set history=200     # Remember 200 commands in the history
set bs=?            # Backspace key mode, e.g. :set bs=eol,start,indent (no space after the commas)
set sw=4            # Set the indent width to 4
set ts=4            # Set the tab width to 4
set noet            # Do not expand tabs into spaces
set et              # Expand tabs into spaces
set winaltkeys=no   # Let GVim capture the Alt key normally
set nowrap          # Turn off line wrapping
set ttimeout        # Allow a time out on terminal key codes (function keys send a sequence of codes starting with Esc)
set ttm=100         # Set the time out on terminal key codes to 100 milliseconds
set term=?          # Set the terminal type, e.g. xterm
set ignorecase      # Ignore case when searching
set smartcase       # Override 'ignorecase' when the search pattern contains uppercase characters
set relativenumber  # Show relative line numbers (the distance from the current line)
set paste           # Enter paste mode (disable indentation and similar options that affect formatting when pasting)
set nopaste         # Leave paste mode
set spell           # Enable spell checking
set hlsearch        # Highlight search matches
set nohlsearch      # Do not highlight search matches
set termguicolors   # Enable 24-bit RGB color in the terminal
set ruler           # Always show the cursor position
set nocompatible    # Do not behave like the original Vi. This must be set at the very beginning
set incsearch       # Show search matches while typing the pattern
set insertmode     # Keep Vim in Insert mode. Use Ctrl+o to execute a command
set ff=unix         # Set the line ending to unix
set ff=dos          # Set the line ending to dos
set ff?             # Show the line ending setting
set hidden          # Allow switching away from a buffer with unsaved changes, or hiding it
set nohidden        # Disallow hiding a buffer with unsaved changes
set termcap         # Print what is received from the terminal and what is sent to it
set guicursor=      # Fix strange characters with NeoVim in SecureCRT/PenguiNet
set t_RS= t_SH=     # Fix strange characters with the Vim 8 terminal function in SecureCRT/PenguiNet
set fo+=a           # Enable automatic formatting of text while typing
set showtabline=?   # When to show the tab page line: 0 never, 1 when there is more than one tab page, 2 always
inoremap vv <Esc>   # In Insert mode, vv works as the <Esc> key
nnoremap gh ^       # In Normal mode, gh moves to the first non-blank character instead of ^
nnoremap gl $       # In Normal mode, gl moves to the end of the line instead of $
```

[↑ Back to contents](#table-of-contents)


## Popular plugins

Appearance
- [gruvbox](https://github.com/morhetz/gruvbox): Retro groove color scheme for Vim.
- [vim-airline](https://github.com/vim-airline/vim-airline): Lean & mean status/tabline for Vim that's light as air.

Development
- [nerdcommenter](https://github.com/preservim/nerdcommenter): Vim plugin for intensely nerdy commenting powers.
- [vim-repeat](https://github.com/tpope/vim-repeat): enable repeating supported plugin maps with ".".
- [vim-surround](https://github.com/tpope/vim-surround): Delete/change/add parentheses/quotes/XML-tags/much more with ease.
- [vim-rainbow](https://github.com/frazrepo/vim-rainbow): Rainbow brackets for Vim.
- [undotree](https://github.com/mbbill/undotree): The undo history visualizer for Vim.

File management
- [vim-startify](https://github.com/mhinz/vim-startify): The fancy start screen for Vim.
- [nerdtree](https://github.com/preservim/nerdtree): A tree explorer plugin for Vim.
- [nerdtree-git-plugin](https://github.com/Xuyuanp/nerdtree-git-plugin): A plugin of NERDTree showing git status.

Markdown
- [markdown-preview.vim](https://github.com/iamcco/markdown-preview.vim): Markdown preview plugin for (neo)vim.
- [vim-markdown](https://github.com/preservim/vim-markdown): Markdown Vim Mode, with syntax highlighting, folding, a table of contents (:Toc) and more.

GitHub
- [vim-gitgutter](https://github.com/airblade/vim-gitgutter): A Vim plugin which shows git diff markers in the sign column and stages/previews/undoes hunks and partial hunks.
- [vim-fugitive](https://github.com/tpope/vim-fugitive): fugitive.vim: A Git wrapper so awesome, it should be illegal.

Search
- [LeaderF](https://github.com/Yggdroot/LeaderF): An efficient fuzzy finder that helps to locate files, buffers, mrus, gtags, etc. on the fly for both vim and neovim.
- [ctrlp.vim](https://github.com/ctrlpvim/ctrlp.vim): Fuzzy file, buffer, mru, tag, etc finder.
- [tagbar](https://github.com/preservim/tagbar): Vim plugin that displays tags in a window, ordered by scope. Press Shift + ? in its window for help.
- [vim-easymotion](https://github.com/easymotion/vim-easymotion): Vim motions on speed.

Other
- [asyncrun.vim](https://github.com/skywind3000/asyncrun.vim): Run Async Shell Commands in Vim 8 / NeoVim and Output to the Quickfix Window.

[↑ Back to contents](#table-of-contents)


## Vim modes

```bash
Normal mode         # Enter with <Esc> or Ctrl+[. The file name (or nothing) is shown at the bottom left
Insert mode         # Enter with i. --INSERT-- is shown at the bottom left
Visual mode         # Enter with v. --VISUAL-- is shown at the bottom left
Select mode         # Enter from Visual mode with Ctrl+g. --SELECT-- is shown at the bottom left
Replace mode        # Enter with R. --REPLACE-- is shown at the bottom left (r replaces one character and does not enter Replace mode)
Command-line mode   # Enter with :, / or ?. Nothing special is shown at the bottom left
Ex mode             # Enter with Q. Like Command-line mode, but stays in Ex mode after each command. Leave with :vi[sual]
```

[↑ Back to contents](#table-of-contents)


## External commands

```bash
:!{cmd}             # Run a one-time shell command, e.g. :!pwd prints the current directory of the Vim session
:!!                 # Repeat the last shell command
:sh[ell]            # Start an interactive shell to run several commands. Type exit to return to Vim
:!ls                # Run the external command ls and wait for it to finish
:r !ls              # Capture the output of the external command ls and insert it below the cursor
:w !sudo tee %      # Write the current file with sudo. Also: :w !sudo tee % > /dev/null
:call system('ls')  # Call the ls command without displaying its output
:!start notepad     # Start Notepad on Windows. silent can be put in front
:sil !start cmd     # Open cmd in the current directory on Windows
:%!prog             # Run the text through a filter program, e.g. :%!python -m json.tool to format JSON
```

[↑ Back to contents](#table-of-contents)


## GUI commands

```bash
:gui                         # Start the GUI on Unix
:gui {fname}                 # Same as above, and edit {fname}
:menu                        # List all menus
:menu {mpath}                # List all menus under {mpath}
:menu {mpath} {rhs}          # Add {rhs} to the menu {mpath}
:menu {pri} {mpath} {rhs}    # Same as above, with priority {pri}
:menu ToolBar.{name} {rhs}   # Add {rhs} to the toolbar
:tmenu {mpath} {text}        # Define a tooltip {text} for the menu {mpath}
:unmenu {mpath}              # Remove the menu {mpath}
```

[↑ Back to contents](#table-of-contents)


## Autocommands

> An autocommand is a command executed automatically when a given event occurs. Autocommands can automate repetitive manual work, which makes editing more efficient and reduces human error.

Syntax of the autocommand:

```bash
:au[tocmd] [group] {event} {aupat} [++once] [++nested] {command}
```

Parameters:

- group: an optional group name, used to manage several autocommands together.
- event: the [event](resources/images/vim-events-type.jpg), or several events, that trigger the command.
- {aupat}: the pattern; the command is only executed for files matching it.
- nested: an optional flag that allows nesting autocommands.
- command: the command, function or script to execute.

```bash
:au[tocmd]                   # List all autocommands, both those defined in the vimrc and those defined by plugins
:au[tocmd]!                  # Remove all autocommands, including those defined by plugins. Use with care
:help autocommand-events     # Help for autocommand events
:help autocmd-patterns       # Help for autocommand patterns
```

Autocommand groups:

```bash
:h[elp] aug[roup]            # Help for autocommand groups
```

> With :augroup, related autocommands can be managed in groups, which makes it easier to list or delete them per group. In the following example the autocommands for C development are put in the "cprograms" group. For another example see the automatic folding in the **[vimrc configuration file](./vimrc)**.

```bash
:augroup cprograms
:    autocmd!
:    autocmd FileReadPost *.c :set cindent
:    autocmd FileReadPost *.cpp :set cindent
:augroup END
```

If several autocommands are defined for the same file and the same event, all of them are executed when the event occurs. Therefore it is recommended to start an autocommand group with :autocmd!, which makes sure no duplicate autocommands exist.

[↑ Back to contents](#table-of-contents)


## Quickfix window

> The quickfix features are very useful for compiling and debugging programs.

```bash
:cope[n] [height]   # Open the quickfix window with the current list of errors. height is the height in lines
:lop[en] [height]   # Open the quickfix window with the location list of the current window
:ccl[ose]           # Close the quickfix window
:lcl[ose]           # Close the window showing the location list of the current window
:cw[indow] [height] # Open the quickfix window if there are recognized errors, otherwise do nothing
:lw[indow] [height] # Same as :cwindow, but for the location list of the current window
:cbo[ttom]          # Put the cursor on the last line of the quickfix window and scroll to make it visible
:lbo[ttom]          # Same as :cbottom, but for the location list window
:copen 10           # Open the quickfix window with a height of 10 lines
:cfir[st]           # Jump to the first error in the quickfix list
:cla[st]            # Jump to the last error in the quickfix list
:cl[ist]            # List all errors in the quickfix list
:cc [N]             # Show the details of error N
:cn[ext]            # Jump to the next error in the quickfix list
:cp[rev]            # Jump to the previous error in the quickfix list
:cold[er]           # Go to the previous (older) error list
:cnew[er]           # Go to the next (newer) error list
:cnew[er] [count]   # Go to the [count]th newer error list. An error message is given if there is none
```

[↑ Back to contents](#table-of-contents)


## File encoding

```bash
:e ++enc=utf8 {file}         # Open {file} as UTF-8
:w ++enc=gbk                 # Write the current file as GBK, whatever its current encoding is
:set encoding                # Show 'encoding', the encoding used inside Vim
:set encoding=UTF-8          # Set 'encoding'. Not recommended: it must be set at startup, see the notes below
:set fileencoding            # Show 'fileencoding', the encoding of the current file
:set fileencoding=UTF-8      # Set 'fileencoding' to UTF-8. The file is written with this encoding
:set fileencodings           # Show 'fileencodings', the list of encodings tried when opening a file
:set fileencodings=ucs-bom,utf-8,gbk,latin1  # Set the list of encodings tried when opening a file
:h[elp] mbyte-options        # Help for the encoding options
```

About the encoding options:

- encoding (abbreviated enc): the encoding used inside Vim, for the buffer text, menu text, messages and so on. It should normally not be changed by the user, and setting it after Vim has started is discouraged and may cause problems. Think of it as Vim's own internal variable: file encoding problems are never caused by 'encoding'.
- fileencoding (fenc): the encoding of the file currently being edited in the current buffer. When the file is written, it is written with this encoding.
- fileencodings (fencs): the list of encodings tried when opening a file. On startup they are tried from first to last, and 'fileencoding' is set to the first that works. Put encodings that are strict first and latin1 last.
- termencoding (tenc): the encoding used by the terminal Vim is working in. When using Vim in a terminal, it should be set to the encoding used by the terminal.

Common encodings in the list:

- ucs-bom: a very strict encoding. A file in another encoding is almost never misdetected as ucs-bom, so it usually goes first.
- utf-8: a fairly strict encoding. Except for very short files it is almost never misdetected, so it usually goes second.
- chinese: a fairly loose encoding. It means GB2312 on Unix and cp936 on Windows, i.e. an alias of GBK.
- cp936: a fairly loose encoding. cp936 is an alias of GBK, a superset of GB2312. It supports traditional Chinese characters and avoids half a character being deleted.
- latin1: the loosest encoding, so it goes last in the list.

> If an encoding is misdetected, the decoded text is shown as unreadable garbled characters. If the real encoding of the file is known, 'fileencodings' can be set to just that encoding, which prevents any fall-back, and the file can be reopened.

[↑ Back to contents](#table-of-contents)


## Help information

```bash
:h[elp] {cmd}       # Show help for the command. :help without an argument shows the help index. Quit with :q
:h tutor            # The Vim tutor, an introductory tutorial
:h quickref         # Quick reference
:h index            # List of all keys and their commands in Vim
:h summary          # Help on using the built-in help system
:h CTRL-H           # What CTRL-H does in Normal mode
:h i_CTRL-H         # What CTRL-H does in Insert mode
:h i_<Up>           # What the <Up> key does in Insert mode
:h pattern.txt      # Help for regular expressions
:h eval             # Help for scripting
:h function-list    # List of functions in Vim script
:h windows.txt      # Help for windows
:h tabpage.txt      # Help for tab pages
:h +timers          # Help for the +timers feature
:h :!               # How to run external commands
:h tips             # The built-in Vim tips
:h set-termcap      # How to set key codes
:viu[sage]          # Show help for Normal mode commands, for Nvi compatibility
:exu[sage]          # Show help for Ex commands, for Nvi compatibility
:ve[rsion]          # Print the Vim version, and the order and location of the config files that are loaded
                        # -------------------- Common help topics --------------------
:h aug[roup]            # Help for autocommand groups
:h internal-variables   # More help on variable scopes
```

[↑ Back to contents](#table-of-contents)


## Fun stuff

```bash
xp                  # Swap two characters
ddp                 # Swap two lines
bi                  # Insert before a word
ea                  # Insert after a word
[N]r<Enter>         # Replace [count] characters with a line break
g Ctrl+G            # Word count: press g, then press Ctrl+g
```

[↑ Back to contents](#table-of-contents)


## Conventions

> The special notation used in this document is defined below.

```bash
[]                  # The characters inside the brackets are optional, which saves typing
[count]             # An optional number, given before a command to repeat it or multiply it
["x]                # An optional register where the text is stored, x can be a-zA-Z0-9". See registers
{}                  # The braces mark a required item of the command that can take different values
{char1-char2}       # A single character in the range from char1 to char2, e.g. {a-z} is a lowercase letter
{motion}            # A motion: a command that moves the cursor
{operator}          # An operator: a command that deletes or changes text
{visual}            # A selected text area: press v, V or Ctrl+v to set the start, then use a motion to select up to the other end
Ctrl+{char}         # {char} typed as a control character, i.e. with Ctrl held down. {char} can be typed in upper or lower case
```

[↑ Back to contents](#table-of-contents)


## Key notation

> These key names are used in the document. They can also be used in :map commands. See the **[vimrc configuration file](./vimrc)**.

```bash
Notation            # Meaning

<Nul>               # character 0
<BS>                # Backspace key
<Tab>               # Tab key
<NL>                # Line feed character
<FF>                # Form feed character
<CR>                # Carriage return, same as <Return> and <Enter>
<Return>            # same as <CR>
<Enter>             # same as <CR>
<Esc>               # Escape key
<Space>             # Space key
<lt>                # less-than sign <
<Bslash>            # backslash \
<Bar>               # vertical bar |
<Del>               # Delete key
<CSI>               # Command sequence introducer
<xCSI>              # CSI when typing in the GUI
<EOL>               # End of line: <CR>, <NL>, <CR><NL> or <NL><CR> depending on the system and 'fileformat'

<Up>                # cursor up key
<Down>              # cursor down key
<Left>              # cursor left key
<Right>             # cursor right key
<S-Up>              # Shift + cursor up key
<S-Down>            # Shift + cursor down key
<S-Left>            # Shift + cursor left key
<S-Right>           # Shift + cursor right key
<C-Left>            # Ctrl + cursor left key
<C-Right>           # Ctrl + cursor right key
<F1> - <F12>        # function keys 1 to 12
<S-F1> - <S-F12>    # Shift + function keys 1 to 12
<Help>              # Help key
<Undo>              # Undo key
<Insert>            # Insert key
<Home>              # Home key
<End>               # End key
<PageUp>            # Page-up key
<PageDown>          # Page-down key

<kHome>             # keypad Home (upper left)
<kEnd>              # keypad End (lower left)
<kPageUp>           # keypad Page-up (upper right)
<kPageDown>         # keypad Page-down (lower right)
<kPlus>             # keypad +
<kMinus>            # keypad -
<kMultiply>         # keypad *
<kDivide>           # keypad /
<kEnter>            # keypad Enter
<kPoint>            # keypad decimal point
<k0> - <k9>         # keypad 0 to 9

<S-...>             # Shift + another key
<C-...>             # Ctrl + another key
<M-...>             # Alt + a key, or Meta + a key
<A-...>             # same as <M-...>
```

[↑ Back to contents](#table-of-contents)


## Online resources

- Latest version of Vim: https://github.com/vim/vim
- Windows version: https://github.com/vim/vim-win32-installer/releases
- Plugin browser: http://vimawesome.com
- Setting the Alt key properly: http://www.skywind.me/blog/archives/2021
- Video tutorials: http://vimcasts.org/
- Chinese help: https://github.com/yianwillis/vimcdoc
- Chinese introduction to Vim: https://github.com/wsdjeg/vim-galore-zh_cn
- Five-minute scripting tutorial: http://www.skywind.me/blog/archives/2193
- Learn Vimscript the Hard Way: http://learnvimscriptthehardway.stevelosh.com/
- Color schemes: https://vimcolorschemes.com/

[↑ Back to contents](#table-of-contents)


## Tips

- Use :h[elp] {cmd} often to learn more about the commands.
- Never use Ctrl+C instead of <Esc>. They have completely different meanings and Ctrl+C easily interrupts a running script in the background.
- Many people use Ctrl+[ instead of <Esc>: with the left little finger on Ctrl and the right little finger on [, it is very convenient once you get used to it.
- If strange characters appear when using the Vim 8 embedded terminal in some terminals, use :set t_RS= t_SH= to fix it.
- If strange characters appear when using NeoVim in some terminals, use :set guicursor= to fix it.
- Use ciw, ci[, ci", ci( and diw, di[, di", di( to quickly change or delete text.
- When moving the cursor within a line, use w b e or W B E instead of h l or the arrow keys: it is much faster.
- Shift is the accelerator key: w b e move slowly, but W B E move fast.
- Summarize new tricks yourself. For example, 0w is easier to type than ^ to move to the first non-blank character of a line.
- Use dip on a blank line to delete all adjacent blank lines. viw selects continuous blank characters.
- Use >8j >} <ap >ap =i} == when indenting, which is much more convenient.
- In Insert mode, when you notice a word is wrong, use Ctrl+W instead of <Backspace>: it is faster.
- y, d and c combine well with f, t and /, e.g. dt) and y/End<cr>.
- c, d and x fill the registers "1 to "9 automatically, and y fills the register "0.
- When selecting text with v, you can press 0 to turn the selection around, which is sometimes useful.
- When writing, you can write a code block, select it and run :!python to replace it with the result.
- After searching, :nohl is often used to remove the highlighting. Consider mapping it to <Backspace>.
- When searching, use Ctrl+R Ctrl+W to insert the word under the cursor. This also works in command-line mode.
- When mapping keys, use noremap by default and only use map when really needed.
- After yanking text with y, press Ctrl+R in command-line mode and then "0 to insert the yanked text.
- GVim under Windows can set rop=type:directx,renmode:5 to improve the display.
- Whenever something feels inefficient, stop and think about the right and efficient way to do it.

[↑ Back to contents](#table-of-contents)


## Books

- [Practical Vim (English)](https://www.amazon.com/Practical-Vim-Edit-Speed-Thought-ebook-dp-B018T6ZVPK/dp/B018T6ZVPK/ref=mt_other?_encoding=UTF8&me=&qid=)
- [Practical Vim (Chinese)](https://book.douban.com/subject/26967597/)
- [Vim command cheat sheet PDF (Chinese)](resources/vim-cheatsheet_zh-CN_v1.0.0.pdf)

[↑ Back to contents](#table-of-contents)


## Vim keyboard diagram

![Vim keyboard diagram](resources/vim-commands_EN.png)

[↑ Back to contents](#table-of-contents)


## References

- https://github.com/skywind3000/awesome-cheatsheets/blob/master/editors/vim.txt
- http://www.lpfrx.com/wp-content/uploads/2008/09/vi.jpg
- https://github.com/glts/vim-cottidie/blob/master/autoload/cottidie/tips
- https://github.com/hobbestigrou/vimtips-fortune/blob/master/fortunes/vimtips
- http://michael.peopleofhonoronly.com/vim/

---

[↑ Back to contents](#table-of-contents)

<div style="page-break-after: always;"></div>

## Copyright & License (MIT)

The full license text follows (identical to the repository `LICENSE` file). Please retain this copyright and permission notice when redistributing or excerpting.

```text
MIT License

Copyright (c) 2021 chloneda

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
