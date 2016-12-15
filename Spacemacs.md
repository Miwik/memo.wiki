# Install

https://github.com/syl20bnr/spacemacs

`sudo apt-get install emacs`  
`git clone https://github.com/syl20bnr/spacemacs ~/.emacs.d`

# Config

emacs

# Shortcuts

Keys | Description  
---|---  
`C-c p C-h` | If you ever forget any of Projectile's keybindings  
`M-m f e R` | Synchronize the ~/.spacemacs configuration file  
`M-m SPC dotspacemacs/test-dotfile` | Check if ~/.spacemacs file is correct  
`M-m b b` | Switch buffers / recent files  

### Cursor motion 

Keys | Description  
---|---  
`C-f` | Move character forward  
`C-b` | Move character backward  
`C-n` | Move next line  
`C-p` | Move previous line  
`M-f` | Move word forward  
`M-b` | Move word backward  
`M-e` | Move sentence forward  
`M-a` | Move sentence backward  
`M-}` | Move paragraph forward  
`M-{` | Move paragraph backward  
`C-e` | Move to end of line  
`C-a` | Move to start of line  
`M->` | Move to end of buffer  
`M-<` | Move to start of buffer  

### Delete  

Keys | Description  
---|---  
`C-d` | Delete character forward  
`DEL` | Delete character backward  
`M-d` | Delete word forward  
`M-DEL` | Delete word backward  
`C-k` | Delete to end of line  
`C-SPC C-a C-w` | Delete to start of line (mark - move to start of line - cut)  
`M-k` | Delete paragraph forward  
`C-x DEL` | Delete paragraph backward  

### Scrolling and Windows  

Keys | Description  
---|---  
`C-v` | Scroll down (toward end of buffer)  
`M-v` | Scroll up (toward beginning of buffer)  
`C-x 0` | Close window  
`C-x 1` | One window on current buffer  
`C-x 2` | Split window verticaly  
`C-x 3` | Split window horizontaly  
`C-x ^` | Grow window verticaly  
`C-x o` | Switch window  

### Cutting and Pasting

Keys | Description  
---|---  
`C-SPC` | Mark one end of region  
`C-w` | Cut (after you mark and move to the other end)   
`M-w` | Copy (after you mark and move to the other end)  
`C-y` | Yank (paste) most recently killed (cut or copied); will also use text currently selected in another application)  
`M-y` | Next most recenlty killed (do `C-y` first, repeat `M-y` to cycle thru all)  

### Files and Buffers  

Keys | Description  
---|---  
`C-x C-f` | Find file (or create if not there); prompts for file name  
`C-x C-s` | Save file  
`C-x C-w` | Write file; prompts for new name  
`C-x s` | Save modifiled buffers; asks about each  
`C-x b` | Select buffer; prompts for buffer name  
`C-x C-b` | List buffers; shows in other window  
`C-x k` | Kill fuller; prompts for buffer name  

### Searching / Replacing

Keys | Description  
---|---  



| Projectile keys | Description |
|---|---|
| `C-c p f` | Display a list of all files in the project. With a prefix argument it will clear the cache first. |
| `C-c p F` | Display a list of all files in all known projects. |
| `C-c p g` | Display a list of all files at point in the project. With a prefix argument it will clear the cache first. |
| `C-c p 4 f` | Jump to a project's file using completion and show it in another window. |
| `C-c p 4 g` | Jump to a project's file based on context at point and show it in another window. |
| `C-c p d` | Display a list of all directories in the project. With a prefix argument it will clear the cache first. |
| `C-c p 4 d` | Switch to a project directory and show it in another window. |
| `C-c p 4 a` | Switch between files with the same name but different extensions in other window. |
| `C-c p T` | Display a list of all test files(specs, features, etc) in the project. |
| `C-c p l` | Display a list of all files in a directory (that's not necessarily a project) |
| `C-c p s g` | Run grep on the files in the project. |
| `M-- C-c p s g` | Run grep on projectile-grep-default-files in the project. |
| `C-c p v` | Run vc-dir on the root directory of the project. |
| `C-c p V` | Browse dirty version controlled projects. |
| `C-c p b` | Display a list of all project buffers currently open. |
| `C-c p 4 b` | Switch to a project buffer and show it in another window. |
| `C-c p 4 C-o` | Display a project buffer in another window without selecting it. |
| `C-c p a` | Switch between files with the same name but different extensions. |
| `C-c p o` | Runs multi-occur on all project buffers currently open. |
| `C-c p r` | Runs interactive query-replace on all files in the projects. |
| `C-c p i` | Invalidates the project cache (if existing). |
| `C-c p R` | Regenerates the projects TAGS file. |
| `C-c p j` | Find tag in project's TAGS file. |
| `C-c p k` | Kills all project buffers. |
| `C-c p D` | Opens the root of the project in dired. |
| `C-c p e` | Shows a list of recently visited project files. |
| `C-c p E` | Opens the .dirs-local.el file of the project. |
| `C-c p s s` | Runs ag on the project. Requires the presence of ag.el. |
| `C-c p !` | Runs shell-command in the root directory of the project. |
| `C-c p &` | Runs async-shell-command in the root directory of the project. |
| `C-c p c` | Runs a standard compilation command for your type of project. |
| `C-c p P` | Runs a standard test command for your type of project. |
| `C-c p t` | Toggle between an implementation file and its test file. |
| `C-c p 4 t` | Jump to implementation or test file in other window. |
| `C-c p z` | Adds the currently visited file to the cache. |
| `C-c p p` | Display a list of known projects you can switch to. |
| `C-c p S` | Save all project buffers. |
| `C-c p m` | Run the commander (an interface to run commands with a single key). |
| `C-c p ESC` | Switch to the most recently selected Projectile buffer. |

| Text navigation keys | Description |
|---|---|

| C-C++ keys | Description |
|---|---|
| `M-m m g a` | open matching file (e.g. switch between .cpp and .h) |
| `M-m m g A` | open matching file in another window (e.g. switch between .cpp and .h) |
| `M-m m D` | disaster: disassemble c/c++ code |
| `M-m m r` | srefactor: refactor thing at point |

# Links

Spacemacs: http://spacemacs.org  
Projectile doc: http://projectile.readthedocs.io/en/latest/usage/  
C-C++ layer: https://github.com/syl20bnr/spacemacs/tree/master/layers/%2Blang/c-c%2B%2B