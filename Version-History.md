### Version 1.0.15

* Fixed problem where renaming a file locally would fail to delete the old version on the Shopify server.
* Added special sub-directory `/snippets/inline-scripts`
* Added post and get products functionality
* Moving other local data to `shopify_dev_utils/local-data`
* Deleting local asset files directly now properly deleted them from the Shopify server.
* Updated `README.md`.

***

### Version 1.0.16
* Added a delay to the page refresh triggered by script events.

***

### Versions 1.0.17, 1.0.18
* Updated second step of the setup instructions from the README.

***

### Version 1.0.19
* Changed command to open browser on windows to "start"

***

### Version 1.0.20
* Changed execFile to exec when using "start" command to open a browser.  This was to make it work for Windows users (not the only solution).

***

### Version 1.0.21
* Fixed typo from previous version.

***

### Version 1.0.22
* Added support for Windows style paths.

***

### Version 1.0.23
* Updated deploy command so that it is functional again.

***

### Version 1.0.31
* When uploading a file that Shopify rejects due to some error(s), a message describing the problem is now provided, rather than just providing the error code. This makes finding liquid errors a lot easier.
* Additional functions have been added that allow performing various API operations on Shopify's REST Admin API.
* When saving a theme file, a better delay has been added before we try to refresh the page, reducing the chance that we refresh the page before the updated file has been received/processed by Shopify.