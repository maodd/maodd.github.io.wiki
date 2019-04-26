1. Open the first file in vim
2.	Type :vsplit to get two panes side by side (tip: maximise the window on your widescreen monitor before you run this command)
3.	Jump to the second pane (Ctrl+w followed by arrow key) and then open the other file :e filename
4.	Turn on scrollbind for this pane with :set scrollbind (you can turn it off later with :set noscrollbind)
5.	Move back to the first pane again (with Ctrl+w and an arrow in the direction you want to go, if you don't use splits a lot then this can be confusing) and turn on scrollbind there too
6.	To align two things (methods in my case but it could be anything), try [line number]zt to get thing you want to the top of the screen, and do the same in the other pane also. You will need to turn off scrollbinding to point to the right place, then turn it on again.
