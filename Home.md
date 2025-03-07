# Madrona Portal:
## Core module for the Madrona Portal Suite

### Authentication with Django
It is unclear how this can be performed outside of a browser at this time. Some of the API documentation below does not rely on authentication (see 'Data Manager'). Others may use Django REST Framework, which is well documented elsewhere. Anything else is not for practical use, and mostly is not even RESTful.

### API Documentation
- No authentication necessary:
   - [Data Manager](https://github.com/Ecotrust/mp-data-manager/wiki/MP-Data-Manager-API-Documentation)
- Authentication required:
   - Visualize (Coming soon!)
   - Drawings (Coming soon!)
   - [Map Groups](https://github.com/Ecotrust/marco-map_groups/blob/main/docs/API_map_groups.md)

### RPC
Several of the older modules still make use to Remote Procedure Calls (RPC) for an API. This is currently provided by RPC4Django. Many of these require authentication (which requires a session ID which is only made available to browsers) and are not useful for external use. However, you can get a full list of what endpoints exist by viewing  your portal's RPC endpoint at `/rpc`.