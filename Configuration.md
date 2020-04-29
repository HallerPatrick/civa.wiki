Civa follows the XDG Base Directory Specification.

The configurations are usually read from `$HOME/.config/civa`.

Civa uses different config files for different purposes.

## Command Bar

UI customization are taken from `.civa.bar.yaml`, where the command bar component can be configured.

Sample config which can also be found in the `examples`:

```
#
#
# Exisiting Components:
#     - cwd
#     - svn
#     - prompt
#     - user
#
---  # Component Order
component_order:  # default order
    - cwd
    - svn
    - prompt

# Style options:
#     - normal
#     - bold
#     - italic
#
# Color options:
#     - red
#     - blue
#     - yellow
#     - black
#     - white
#     - green
#

cwd:  # default
    style: bold
    color: yellow

svn:
    style: bold
    color: yellow
    sorround:
        left: "["
        right: "]"

prompt:
    style: bold
    color: blue
    symbol: "λ"
```

