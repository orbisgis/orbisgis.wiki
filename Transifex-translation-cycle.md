#Transifex configuration.

The python file in tools will call `mvn gettext:gettext` in order to update all .pot files in the project tree.

To send to transifex new translation keys:

```bash
cd tools/
python internat.py
tx push -s
```

To retrieve updated translations from transifex.

```
tx pull -a --minimum-perc=1
```

This will update all po files. A commit then a pull request has to be done in order to be published into the final binary.
