This page lists bugs from the packages `onedrived` is dependent on that affect `onedrived`'s design and behavior.

### `onedrive-sdk-python`

1. [API for updating subscription is broken](https://github.com/OneDrive/onedrive-sdk-python/issues/95). 
   `onedrived` uses the existing API components to override the buggy method. See `od_api_helper.py`.

2. [API for creating a subscription does not exist](https://github.com/OneDrive/onedrive-sdk-python/issues/94).
   `onedrived` used the existing API components to build a routine to create subscriptions. See `od_api_helper.py`.

3. [API for fetching recently used files is not implemented](https://github.com/OneDrive/onedrive-sdk-python/issues/92).
   `onedrived` decides not to use this API.

...
