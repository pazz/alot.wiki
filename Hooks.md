Refresh index upon send:
------------------------

```python
def post_send(ui, dbman, accountman, config):
    ui.interpret_commandline('!notmuch new')
```