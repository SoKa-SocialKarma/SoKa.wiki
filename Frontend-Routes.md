# Frontend Routes

<div align="center" id="front-routes">


|Frontend Route|HTTP Method|Backend Endpoint|
|:------:|:---------:|:---------:|
|`/`|<sub>GET</sub>|<kbd>/users?limit=10</kbd>|
|`/demo`|<sub>GET</sub>|<kbd>/users?limit=10</kbd>|
|`/signup`|<sub>POST</sub>|<kbd>/users</kbd>|
|`/login`|<sub>GET</sub>|<kbd>/users/:id</kbd>|
||||
|`/users/:id/edit`|<sub>PUT</sub>|<kbd>/users/:id</kbd>|
|`/users/:id/delete`|<sub>DELETE</sub>|<kbd>/users/:id</kbd>|
|`/users/:id`|<sub>GET</sub>|<kbd>/users/:id</kbd>|
||||
|`/users/:id/feed/friends`|<sub>GET</sub>|<kbd>/users/:id/feed/friends</kbd>|
|`/users/:id/feed/radius`|<sub>GET</sub>|<kbd>/users/:id/feed/radius</kbd>|
|`/users/:id/feed`|<sub>GET</sub>|<kbd>/users/:id/feed</kbd>|


|[<sub>Method & Endpoint</sub>](#be-routes)|[<sub>Description</sub>](#be-routes)|
|--|--|
|<sup>GET `/`</sup>|<sub><li><span>&ensp;Renders landing page of Soka </span></li></sub>|
|<sup>GET `/demo`</sup>|<sub><li><span>&ensp;Renders a fully functional demo Soka app</span></li></sub>|
|<sup>POST `/signup`</sup>|<sub><li><span>&ensp;Render a signup page for new user</span></li></sub>|
|<sup>GET `/login`</sup>|<sub><li><span>&ensp;Renders an authentication page</span></li></sub>|
|<sup>GET `/users/:id/edit`</sup>|<sub><li><span>&ensp;Renders the configuration of current <kbd>users/:id</kbd></span></li></sub>|
|<sup>GET `/users/:id/delete`</sup>|<sub><li><span>&ensp;Renders a delete confirmation for current <kbd>users/:id</kbd> </span></li></sub>|
|<sup>GET `/users/:id`</sup>|<sub><li><span>&ensp;Renders the current <kbd>users/:id</kbd>'s profile</span></li></sub>|
|<sup>GET `/users/:id/friends`</sup>|<sub><li><span>&ensp;Renders the current <kbd>users/:id</kbd>'s friends</span></li></sub>|
|<sup>GET `/users/:id/radius`</sup>|<sub><li><span>&ensp;Renders a map with current <kbd>users/:id</kbd>'s location & nearby users</span></li></sub>|
|<sup>GET `/users/:id/feed`</sup>|<sub><li><span>&ensp;Renders potential matches of current <kbd>users/:id</kbd> </span></li></sub>|


</div>