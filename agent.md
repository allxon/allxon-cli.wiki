Execute or update Allxon Agent Utilities.

## `install`
Install or update Allxon Agent.

**Options**

`--no-ui`: Not install Allxon Agent UI.

`--group-code TEXT`: Pair the device through group code.

**Example**
```bash
# default install
allxon-cli agent install

# install and pair device through group code
allxon-cli agent install --group-code X87FG1
```

## `uninstall`
Uninstall Allxon Agent.

**Example**
```bash
allxon-cli agent uninstall
```

## `info`
Get the current Allxon Agent status

**Example**
```bash
allxon-cli agent info
```
