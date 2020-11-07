Here are some examples how users configured their address books.  The most basic examples can also be found in the [official docs](https://alot.readthedocs.io/en/latest/configuration/contacts_completion.html).  But maybe you can find some more specialized ways to do it here :)

# Custom shell script with mutt like output

I (@lucc) use a custom shell script which queries email addresses from several sources much like the old [lbdb](https://www.spinnaker.de/lbdb/).  But my script also caches the email addresses in order to be fast even with slow backends. It is [published here](https://github.com/lucc/abq)

The alot config for this is strait forward, because the script uses mutt's format.
```
[[[abook]]]
type = shellcommand
command = abq.sh
regexp = '^(?P<email>[^@]+@[^\t]+?) *\t *(?P<name>[^\t]+)(\t.*)?'
```