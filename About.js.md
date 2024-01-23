# aboutPage Module

This module is responsible for creating and rendering the **About** page on the webapp. It exports aboutPage.

## How the module is used

```Javascript
import { dom } from "./dom.js";

export function aboutPage() {
  // code to render page
}
```

## aboutPage

The '**aboutPage**' function creates the '**About**' section of the webapp. It integrates with the '**blobsFunctionality** function to enable interactive blob elements.

### 1. **Creating the About section**

```Javascript
const aboutWrapper = dom.create('section', 'aboutSection');
```

### 2. **Adding the heading**

```Javascript
const aboutH1El = dom.createAndAppend(aboutWrapper, 'h1', 'aboutH1', 'About');
```

### 3. **Creating div container**

```Javascript
const aboutDivEl = dom.createAndAppend(aboutWrapper, 'div', 'aboutDiv');
```

### 4. **Adding subheading**

```Javascript
const aboutH2El = dom.createAndAppend(aboutDivEl, 'h2', 'aboutH2', 'Catch blobs to find out');
```

### 5. **Blob functionality:** Calls the '**blobsFunctionality**' function to enable blobs. 

```Javascript
blobsFunctionality();
```

### 6. **Returning the About section:** The '**About**' section is returned, ready to be appended to the DOM.

```Javascript
return aboutWrapper;
```

## aboutPage()

**Purpose:** To create and set up the '**About**' section of the webapp, complete with headings, a subheading, and interactive blobs.

**Returns:** A DOM element representing the '**About**' section, which can be appended to the webpage.

# blobsFunctionality Module

This module is responsible for handling click events on blob elements on the webapp. It exports blobsFunctionality. 

## How the module is used

```Javascript

export function aboutPage() {
  blobsFunctionality()
}

function blobsFunctionality() {
  // code to render page
}
});
```

## blobsFunctionality

The **blobsFunctionality ** function sets eventlisteners on all the elements with the '.blob' class. When a user clicks on a blob element, a series of actions are performed based on the current state of the page.

## Events

### 1. **Blob elements:** The function selects all elements with the '.**blob**' class and iterates over them. 

```Javascript
const blobs = document.querySelectorAll('.blob');
```

### 2. **Event listener:** Every blob has an event listener that activates when the user interacts with the blobs.

```Javascript
blobs.forEach((blob, index) => {
  blob.addEventListener('click', () => {
    // code for event logic
  });
});
```

### 3. **Condition:** If the page is not an 'about-page', the function exists without the following actions.

```Javascript
if (!document.body.classList.contains('about-page')) return;
```

### 4. **Previously clicked blobs:** If a blob has already been clicked, it goes back to its original form.

```Javascript
const previouslyCLicked = document.querySelector('.clickedBlob');
if (previouslyClicked) {
  // code for resetting the previously clicked blob
}
```

### 5. **Clicked blob:** Currently clicked blob is given unique classes and its text content is shown.

```Javascript
blob.classList.add('blobClicked' + (index + 1));
blob.classList.add('clickedBlob);
blob.querySelector('.blobText').style.display = 'flex';
```

## blobsFunctionality()

**Purpose:** To handle click events for blob elements on the webapp.

**Returns:** Nothing. The function modifies DOM elements based on user interaction.