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

## Change From: address based on destination
Sometimes you want to change your From address based on where is the destination. I.e. you want to use work email address for company domain, project email address when addressing some mailing list and personal address otherwise. This will override every other setting:
```
import re

transitions = [
    ('.*work-domain\.com.*',
     'Your Name <from@work-domain.com>'),
    ('.*devel-list@project.com.*',
     'Your Name <from@project.com>')
    ]

addr_trans = []
for addr, fr in transitions:
    addr_trans.append((re.compile("(To|Cc): %s" % addr, re.MULTILINE),
                       "From: %s" % fr))

def pre_edit_translate(bodytext, ui, dbm):
    fromre = re.compile('^From: .*$', re.MULTILINE)
    for addr, new_from in addr_trans:
        if addr.search(bodytext):
            bodytext = re.sub(fromre, new_from,
                              bodytext)
    return bodytext
```