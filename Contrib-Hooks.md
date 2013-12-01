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


## Check for missing attachment before sending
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

## Manually marking a Github notification as read
Github automatically marks a notification as read if one views the corresponding
email in a html-aware mailclient. This is done by a getting a small invisible 1-pixel
beacon image. alot does not download this image per default. If you want to manually
mark some github notification as seen, you can define the hook below and triger
it using `call`:

```python
import re
import urllib2


def github_mark_read(ui):
    msg = ui.current_buffer.get_selected_message()
    msgtext = str(msg.get_email())
    r = r"img src='(https://github.com/notifications/beacon/.*.gif)'"
    beacons = re.findall(r, msgtext)
    if beacons:
        urllib2.urlopen(beacons[0])
        ui.notify('removed from github notifications:\n %s' % beacons[0])
```
If you want to mark the focussed message (in thread mode) as read by hitting `$`,
add the following to the binding section of the config:

```
[[bindings]]
  [[thread]]
    $ = call hooks.github_mark_read(ui)
```

## Automatically construct list unsubscribe mails
https://github.com/pazz/alot/issues/656

This allows to construct unsubscribe mails for mailing lists by
checking if (in thread mode) the currently highlighted message has a `List-unsubscribe`
header that contains a mailto-string.
The `parse_mailto` helper is also available as `alot.helpers.parse_mailto`.

With the hooks defines as below, use `call hooks.unsubscribe()` to trigger the function.
This can of course also be bound to a keypress.

```python
def mailto(mailto_str):
    """
    Interpret mailto-string
    :param mailto_str: the string to interpret. Must conform to :rfc:2368.
    :return: pair headers,body. headers is a dict mapping str to lists of str,
             body is a str.
    :rtype: (dict(str-->[str,..], str)
    """
    import urllib
    mtrexp = r'mailto:(.*?)[\?\&]([\w\&\=]*)'
    M = re.search(mtrexp, mailto_str)
    if M is not None:
        to = urllib.unquote(M.group(1))
        parms = M.group(2).split('&')

        parms = dict(s.split('=') for s in parms)

        body = u''
        headers = {}
        headers['To'] = [to]
        for k, v in parms.items():
            if k is 'body':
                body = urllib.unquote(parms.get('body', u''))
            else:
                headers[k] = [urllib.unquote(v)]
        return (headers, body)
    else:
        return (None, None)

def unsubscribe():
    from alot.db.envelope import Envelope
    from alot.buffers import EnvelopeBuffer
    msg = ui.current_buffer.get_selected_message()
    e = msg.get_email()
    uheader = e['List-Unsubscribe']
    dtheader = e.get('Delivered-To', None)

    if uheader is not None:
        M = re.search(r'(mailto:\S*[\?\&][\&\=\w]*)', uheader)
        if M is not None:
            mtstring = M.group(1)
            headers, body = mailto(mtstring)
            if headers is not None:
                if dtheader is not None:
                    headers['From'] = [dtheader]

                env = Envelope(bodytext=body, headers=headers)
                ui.buffer_open(EnvelopeBuffer(ui, env))
    else:
        ui.notify('focussed mail contains no \'List-Unsubscribe\' header',
                  'error')
```