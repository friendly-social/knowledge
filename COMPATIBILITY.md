# Friendly Compatibility

I think standard approaches to compatibility will not work well for Frienldy. Mainly because it will introduce a lot of corporate-like code in our codebase that will be harder to maintain with the small team we have.

I think all clients should support blocking update screen that says "Your app is too old, please update". Much like many games do. Apps that support offline navigation may allow further offline navigation within the app without making any actual requests.

When we will have websockets, it will be like one of the statuses in here:

- Waiting for network (no connection)
- Loading (there's connection, but web socket not connected yet)
- Success
- App update needed

This will be achieved by clients reporting what version of backend they use in the first request and server deciding whether it supports this version or not.

When we go to a proper release cycle that is release once a quarter, backend will drop old clients support once we are in the new quarter. That will give time for developers to update their clients.
