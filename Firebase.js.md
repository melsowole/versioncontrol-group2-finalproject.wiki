# Firebase Module

Firebase.js handles the communication with the Firebase API. The module exports the `firebase` constant containing several methods, documented below.

## How to Use the Module

```Javascript
import { firebase } from "./modules/firebase.js";

firebase.GET()
```

## Methods

### GET()

**Purpose**: Get all the messages from the Firebase database.

**Returns**: A promise of the messages in the database.

**Usage Example:**

```Javascript
firebase.GET().then(data =>{
    console.log(data)
})
```

---

### POST(message)

**Purpose**: Post a new message to the Firebase database.

**Parameters**:

- `message`: An object containing the new message to be posted to the database, must contain keys: `author`, `content`, and `mood`.

**Returns**: The ID of the added message, or false if response is not ok.

**Throws**:

- If `message` is not provided, it throws an error with the message: "ERROR: The 'message' parameter in the function is required and missing."
- If `message` does not include the required keys, it throws and error with the message: "ERROR: The 'message' parameter must iinclude 'author'. 'content' and 'mood' as keys."

**Usage Example:**

```Javascript
const message = {author: "Anonymous", content: "A new message", "mood": "happy"};

firebase.POST(message)
```
