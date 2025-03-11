# Madrona Portal:
## Core module for the Madrona Portal Suite

### Authentication with Django
If you can load an HTML page in your workflow and capture cookies, the endpoint for loading the login form (if available) is at `/account/`. After successful authentication, two cookies are added to your browser: `csrftoken` and `sessionid`. Both of these have an expiration you should be mindful of if you are storing remotely. Of these, `sessionid` is the one you will need to provide for most of the authentication-required API calls below.

Some of the API documentation below does not rely on authentication (see 'Data Manager'). Others may use Django REST Framework, which is well documented elsewhere. Anything else requires using a browser to capture those cookies.

### API Documentation
- [Data Manager](https://github.com/Ecotrust/mp-data-manager/wiki/MP-Data-Manager-API-Documentation)
- Visualize (Coming soon!)
- [Drawings](https://github.com/Ecotrust/mp-drawing/blob/main/API.md)
- [Map Groups](https://github.com/Ecotrust/marco-map_groups/blob/main/docs/API_map_groups.md)

### RPC
Several of the older modules still make use to Remote Procedure Calls (RPC) for an API. This is currently provided by RPC4Django. Many of these require authentication (which requires a session ID which is only made available to browsers, see above). However, you can get a full list of what endpoints exist by viewing  your portal's RPC endpoint at `/rpc`.