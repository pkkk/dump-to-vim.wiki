Welcome to the dump-to-vim wiki!

# Description
DumpToVim is plugin for [Terminator](http://gnometerminator.blogspot.com/p/introduction.html) terminal emulator.
It allows to dump current terminal content (with scrollable history) and immediately displays it in Vim editor.

# Benefits
* Vim-based, with all its features available:
 * handy keyboard-based search
 * mouseless copying to clipboard (check Vim's xterm_clipboard feature)
 * save to file (if you need dump later)
* Works nice with Text-based user interface applications (top, aptitude, remote ssh sessions, etc)

# Installation
Just copy dump_to_vim.py to Terminator's plugins directory (e.g. in Debian/Ubuntu: /usr/share/terminator/terminatorlib/plugins) and it will appear in Terminator's Preferences->Plugins tab

# Usage
* Replaces Terminator's standard search
* Press Ctrl-Shift-F (default shortcut for search assumed) and new Vim terminal will appear in split pane right to your terminal

### Screenshots
![screenshot_htop](https://github.com/pkkk/dump-to-vim/blob/master/screenshots/terminator_dumptovim_htop.png)
![screenshot_ssh](https://github.com/pkkk/dump-to-vim/blob/master/screenshots/terminator_dumptovim_ssh.png)