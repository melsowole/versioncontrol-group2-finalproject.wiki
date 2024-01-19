# Blob Page Module

This module is responsible for rendering the blob page. It exports blobsPage.

## How the module is used

```Javascript
import { blobsPage } from "./modules/blobs.js";

displayLanding.then(() => {
     document
          .querySelector(".page-content")
          .append(blobsPage());
});
```