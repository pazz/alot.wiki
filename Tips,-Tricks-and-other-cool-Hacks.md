This page collects some neat things you can already do with alot even if they are not super obvious from the documentation.

## Saved buffer layouts
You can have a certain set of buffers in a predefined order (a buffer layout) opened for you, every time you start alot. Try to put this in the config file:
```
initial_command = bufferlist; taglist; search foo; search bar; buffer 0
```

## Folding certain messages when opening a thread buffer
Some people like to fold unread or spam messages when they open a new thread (may for a better overview). Or any other combination you can think of. This is pretty easy with a custom keybinding. You just bind `enter` to something more complicated than the default `select` in search buffers. The initial `select` will open the thread buffer and all further commands will be executed there. For example to unfold only unread messages *and* the last message in the thread:
```
[bindings]
  [[search]]
    enter = select; fold *; unfold tag:unread; move last; unfold
```