# Icons Module

The icons module stores and handles the mood icon of the application. The module exports the function `icons` which is called with the desired icon name as an argument.

## How to Use the Module

```Javascript
import { icons } from "./icons.js";

const element = document.createElement("div");

element.innerHTML = icons("mad");
```

### Valid Arguments

The function accepts the following arguments:
- `"happy"`
- `"sad"`
- `"turbulent"`
- `"mad"`

### Throws
- If the function is called using an invalid argument, it throws: "ERROR: Icons() called with invalid icon name."


