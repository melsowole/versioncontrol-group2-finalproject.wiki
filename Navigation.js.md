# Navigation Module

This module imports the page-content and creates a function for opening each page depending on which button the user clicks. Then,exports function to index.js where the add.Eventlistener for the buttons is added.

## How the module is used

```Javascript
import { contactPage } from "./contact.js";
import { aboutPage } from "./about.js";
import { createPostHeader, createNewPost } from "./postPage.js";
```

## openPage

This function clears the existing content in the ".page-content" element
and append the provided content to the page.

```Javascript
function openPage(content) {
    const pageContent = document.querySelector(".page-content");
    pageContent.innerHTML = "";
    pageContent.append(content);
}
```

## export openPage

Utilizes the openPage function to open the contact page by calling
"contactPage()"

```Javascript
export function openContactPage() {
    openPage(contactPage());
}
```
