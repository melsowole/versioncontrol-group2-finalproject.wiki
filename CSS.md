# Blobs

## Animation

The blobs float vertically from top to bottom bu using keyframes, and by using an alternate-reverse direction together with an infinite iteration count they never stop floating. 

```JavaScript
.blob {
    animation-name: blob;
    animation-duration: 10s;
    animation-iteration-count: infinite;
    animation-direction: alternate-reverse;
}

@keyframes blob {
    from {top: 450px;}
    to {top: 130px;}
}
```

## Functionality

An eventlistener adds a unique class to current blob when pressing it. 

```JavaScript
blob.addEventListener("click", () => {
    // other code
    blob.classList.add("clickedBlob");
}
```

## Style rules

That class then has specific style rules. For the blobs to be able to protrude the surface they're z-index needs to be higher than the filter's laying on top of them.

```JavaScript
.about-page .clickedBlob{
    // other styles
    z-index: 1;
}
```

## Text content

The text content of the blobs also rise to the surface in this state using keyframes. In mobile view it slides in from the left, and in desktop view it slied in from the right. That is because of the position of the menu bar. The text content is added using HTML.

```JavaScript
@keyframes slideInFromLeft {
    0% {
      transform: translateX(-100%);
      opacity: 0;
 
    }
    100% {
      transform: translateX(0);
      opacity: 1;

    }
}

.blobText {
    animation: slideInFromLeft 1s ease forwards;
}
```

