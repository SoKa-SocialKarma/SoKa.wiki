# Frontend Routes

<div align="center" id="front-routes">


|Frontend Route|HTTP Method|Backend Endpoint|
|:------:|:---------:|:---------:|
|`/`|<sub>GET</sub>|<kbd>/users?limit=10</kbd>|
|`/demo`|<sub>GET</sub>|<kbd>/users?limit=10</kbd>|
|`/signup`|<sub>POST</sub>|<kbd>/users</kbd>|
|`/login`|<sub>GET</sub>|<kbd>/users/:id</kbd>|
||||
|`/users/:id/location`|<sub>GET</sub>|<kbd>/users/:id/location</kbd>|
|`/users/:id/friends`|<sub>GET</sub>|<kbd>/users/:id/friends</kbd>|
|`/users/:id/karma`|<sub>GET</sub>|<kbd>/users/:id/karma</kbd>|
|`/users/:id/feed`|<sub>GET</sub>|<kbd>/users/:id/feed</kbd>|
||||
|`/users/:id/goodbye`|<sub>DELETE</sub>|<kbd>/users</kbd>|
|`/users/:id/edit`|<sub>PUT</sub>|<kbd>/users/:id</kbd>|



|[<sub>Method & Endpoint</sub>](#be-routes)|[<sub>Description</sub>](#be-routes)|
|--|--|
|<sup>GET `/users/:id/karma`</sup>|<sub><li><span>&ensp;Returns the current Karma of <kbd>users/:id</kbd> using a data visualization chart </span></li></sub>|

</div>