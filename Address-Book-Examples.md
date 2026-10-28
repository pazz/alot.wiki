Here are some examples how users configured their address books.  The most basic examples can also be found in the [official docs](https://alot.readthedocs.io/en/latest/configuration/contacts_completion.html).  But maybe you can find some more specialized ways to do it here :)

# Custom shell script with mutt like output

I (@lucc) use a custom shell script which queries email addresses from several sources much like the old [lbdb](https://www.spinnaker.de/lbdb/).  But my script also caches the email addresses in order to be fast even with slow backends. It is [published here](https://github.com/lucc/abq)

The alot config for this is straightforward, because the script uses mutt's format.
```
[[[abook]]]
type = shellcommand
command = abq.sh
regexp = '^(?P<email>[^@]+@[^\t]+?) *\t *(?P<name>[^\t]+)(\t.*)?'
```

# Import contact "From: address <email.address@xxx.com>" to abook

The abook integration of alot is great, but manually adding new contacts is tedious.  

The following hook extracts the contact of a sender and imports it to the default abook addressbook:

`add_to_abook.py`
~~~
#!/usr/bin/env python3
import subprocess
import sys
from email import policy
from email.parser import BytesParser

msg = BytesParser(policy=policy.default).parsebytes(sys.stdin.buffer.read())
sender = str(msg.get('From', ''))
# pass the header on stdin, never through a shell: it is written by the sender
subprocess.run(['abook', '--add-email-quiet'],
               input=f'From: {sender}\n', text=True, check=True)
~~~
in the `config`:
~~~
[bindings]
   x = pipeto /home/rob/.config/alot/add_to_abook.py
~~~
Behaviour: With the email open (`tread mode`), press `x` to e(x)tract the Sender name/ address (From: ) and to import it to the abook. This hook should work on platforms that support the command line syntax: `echo "From: Donald D. Duck <dduck.jr@disney.com>" | abook --add-email-quiet`.

# Contact management with **khard** <https://github.com/scheibler/khard/>
## Advantages
- Synchronizing local contacts with my Nextcloud vCard DB is possible.  <https://vdirsyncer.pimutils.org/en/latest/tutorials/>
- Contacts locally and remotely stored (redundancy/backup).
- Same address book on all computers.
- Editing of vCard contacts with kaddressbook (<https://apps.kde.org/kaddressbook/>).
## Migration of abook contacts
- export abook DB to vCard file (.vcf) <https://pypi.org/project/abook/>
- import to NextCloud contacts. 
## Autocompletion in alot
Entry in the `.config/alot/config` (for each account):
~~~
[[account]] 
        ...
        [[[abook]]]
               type = shellcommand
               command = khard email --remove-first-line --parsable
               regexp = '^(?P<email>[^@]+@[^\t]+)\t+(?P<name>[^\t]+)'
~~~