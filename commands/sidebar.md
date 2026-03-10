# wp sidebar

Lists the registered sidebars available in the current WordPress installation.

A [sidebar](https://developer.wordpress.org/themes/functionality/sidebars/) is any widgetized area of a theme where widgets can be added and managed.

### EXAMPLES

    # List sidebars
    $ wp sidebar list --fields=name,id --format=csv
    name,id
    "Widget Area",sidebar-1
    "Inactive Widgets",wp_inactive_widgets
