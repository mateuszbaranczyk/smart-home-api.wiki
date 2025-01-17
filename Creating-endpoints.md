### User Guide for Creating Endpoints for Devices and Apps

1. Open `<domain>/discover`, and let the API find the devices. You will be redirected to a list of bulbs that were found.
2. Navigate to `<domain>/bulbs/<name>` to change the device name.
3. Use one of the following endpoints — `/colors`, `/temperatures`, `/timers`, or `/brightnesses` — to create a preset.
4. Finally, create an endpoint to be used by the watch app at <domain>/endpoint.

After completing these steps, the watch app will be able to use the created endpoints.