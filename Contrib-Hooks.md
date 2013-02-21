# User-Contributed Hooks

## Auto-Bcc
https://github.com/pazz/alot/issues/563#issuecomment-13717496
```
def pre_envelope_send(ui, dbm):                                                 
        ADDR = "some@mail.com"                                   
        BCC_ADDR = "mail@example.org"                               
        from_fulladdr = ui.current_buffer.envelope.get_all("From")[0]           
        if ADDR in from_fulladdr:                                               
                ui.current_buffer.envelope.add("Bcc:", BCC_ADDR)
```


## Check for missing attachment before sending:
https://github.com/pazz/alot/issues/395#issuecomment-13859844
```
from twisted.internet.defer import inlineCallbacks
import re

@inlineCallbacks
def pre_envelope_send(ui, dbm):
    e = ui.current_buffer.envelope
    if re.match('.*[Aa]ttach', e.body, re.DOTALL) and\
       not e.attachments:
        msg = 'no attachments. send anyway?'
        if not (yield ui.choice(msg, select='yes')) == 'yes':
            raise Exception()
```