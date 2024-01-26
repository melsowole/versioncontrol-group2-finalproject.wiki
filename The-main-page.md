# Chatpage module

This is the main page that contains the message feed and on the same page you can also write new posts to post to the feed.

## The feed (feed.js)
### How the module is used:

``` Javascript
import { dom } from "./dom.js";
import { firebase } from "./firebase.js";
import { icons } from "./icons.js" 
```

How the messages are added to the feed:


``` Javascript
export function renderFeed()
```


## The pop-up for adding new post (postPage.js)

### How the module is used:

``` Javascript
import { dom } from "./dom.js";
import { firebase } from "./firebase.js";
import { icons } from "./icons.js";
import { renderFeed } from "./feed.js";
```

``` Javascript
function createNewPost()
```

## Creating pop-up section:

``` Javascript
const newPostDiv = dom.create("section", "newPostDiv"); 
```

## Making it appear on the DOM

``` Javascript 
return newPostDiv;
```

## Closing the pop-up

```Javascript
function closeCreateNewPost ()

document.addEventListener('click', (event) =>{})
```

### CSS used to style the main page

```posts.css, chat.css and style.css```

### Features from collaborators

``` Character counter when writing a new post```

``` Timestamp on posted messages ```

``` Sound when posting something new```

