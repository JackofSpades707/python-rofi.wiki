```
#!/usr/bin/env python3

import subprocess
from rofi import Rofi
import pyperclip


def build_options(num=500):
    manager = '/usr/bin/anamnesis'
    flags = '-l {}'.format(num)
    out = subprocess.Popen([manager, flags], stdout=subprocess.PIPE).communicate()[
        0].decode('utf-8').splitlines()
    options = []
    for i in out:
        if i == ' id | clip' or i == '-------------------':
            continue
        i = i.lstrip('(')
        i = i.rstrip(')')
        i = i.replace("'|', u", '')
        i = i[5:-1]
        options.append(i)
    return options


def Main():
    r = Rofi()
    options = build_options()
    prompt = r.select('>', options, message='Select an item to copy to your clipboard')
    if prompt == (-1, -1):  # Exited rofi
        raise SystemExit
    print("Copying {}".format(options[prompt[0]]))
    pyperclip.copy(options[prompt[0]])


if __name__ == '__main__':
    Main()
```

This is an example clipboard manager using python-rofi