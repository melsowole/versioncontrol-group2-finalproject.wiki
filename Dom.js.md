# DOM Module

Dom.js handles recurring DOM manipulation. The module exports the `dom` constant containing several methods, documented below.

## How to Use the Module

```Javascript
import { dom } from "./modules/dom.js";

const element = dom.create('div');

dom.createAndAppend(element, 'p', 'a-class-name', 'Hello World!')

```

## Methods

### create(tagName, [classes], [textContent])

**Purpose**: Creates a dom element with the specified tag name, optional classes, and text.

**Parameters**:

- `tagName`: A string representing the desired HTML element.
- `classes` [optional]: A string or array of strings containing classes to add to the element.
- `textContent` [optional]: A string representing the text content of the element.

**Returns**: A DOM element representing the created HTML element.

**Throws**:

- If `tagName` is not provided, it throws and error with the message: "ERROR: The 'tagName' parameter in dom.create() is missing"

**Usage Example:**

```Javascript
const elemOne = dom.create('p', 'aClass', 'Hello World!');

const elemTwo = dom.create('p', ['oneClass', 'anotherClass'], 'Hello World, again!')

document.body.append(elemOne, elemTwo);
```

---

### createAndAppend(parent, tagName, [classes], [textContent])

**Purpose**: Create a DOM element with optional classes and text content, then appends it to a specified parent DOM element.

**Parameters**:

- `parent`: The parent DOM element to which the new element will be appended.
- `tagName`: A string representing the desired HTML element.
- `classes` [optional]: A string or array of strings containing classes to add to the element.
- `textContent` [optional]: A string representing the text content of the element.

**Returns**: A DOM element representing the created HTML element.

**Throws**:

- If `parent` is not a DOM element, it throwsn an error with the message: "ERROR: The 'parent' argument in dom.createAndAppend() must be a valid DOM element."
- if `tagName` is not provided, it throws an error with the message: "ERROR: The 'tagName' argument in dom.createAndAppend() must be a valid HTML tag name."

**Usage Example**:

```Javascript

const elem = dom.createAndAppend(document.body, 'p', '', 'Hello World!');

```
