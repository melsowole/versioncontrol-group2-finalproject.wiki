# Landing Page Module

This module is responsible for rendering the landing page. It exports `displayLanding`.

## How the module is used

```Javascript
import { displayLanding } from "./modules/landing.js";

displayLanding.then(() => {
    // code to render page
});
```

## displayLanding

DisplayLanding is a promise that resolves based on certain conditions, leading to the rendering of the main content.

### Resolve condition
The promise accesses the browser's session storage to check if the user is visiting the page for the first time within a given session or not. If the user only refreshes the page, the promise resolves immediately, and the landing page is not displayed.

**Resolving the Promise When Refreshing The Page**:
```Javascript
if (sessionStorage.getItem("refresh")) {
    return resolve(); 
  }

  sessionStorage.setItem("refresh", true);
```

If the landing page should be displayed, the HTML is rendered using `landingPage()`, and after it has been displayed for a few seconds, the promise is then resolved.

**Resolving the Promise After Displaying the Landing Page**:
```Javascript
  const landing = landingPage();
  pageContainer.append(landing);

  const fadeTime = 1000;
  const displayTime = 2000;

  setTimeout(() => {
    pageContainer.classList.add("fade-out");

    setTimeout(() => {
      landing.remove();

      document.querySelector("h1").classList.add("hide-on-mobile");
      pageContainer.classList.remove("fade-out");

      resolve();
    }, fadeTime);
  }, displayTime);
```


## landingPage()

**Purpose**: Render the HTML of the landing page.

**Returns**: The DOM representing the HTML elements.



