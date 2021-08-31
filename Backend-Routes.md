# Backend Routes Table



<div align="center" id="be-routes">

|HTTP Method|Controller|Action|URL|
|:---------:|:--------:|:----:|:-:|
|GET|Users|SHOW|/users|
|POST|Users|CREATE|/users|
|GET|Users|SHOW|/users/:id|
|PUT|Users|UPDATE|/users/:id|
|DELETE|Users|DESTROY|/users|
|GET|Feed|SHOW|/users/:id/feed|
|GET|Feed|SHOW|/users/:id/friends|
|GET|Feed|SHOW|/users/:id/location|
|GET|Match|SHOW|users/:id/karma|

|[<sub>Method & Endpoint</sub>](#be-routes)|[<sub>Description</sub>](#be-routes)|
|--|--|
|<sup>GET `/users/:id/feed`</sup>|<sub><li><span>&ensp;Returns the matching proposal based on <kbd>users/:id</kbd>'s interests</span></li></sub>|
|<sup>GET `/users/:id/friends`</sup>|<sub><li><span>&ensp;Returns the <kbd>users/:id</kbd>'s friends</span></li></sub>|
|<sup>GET `/users/:id/location`</sup>|<sub><li><span>&ensp;Returns the <kbd>users/:id</kbd>'s potential partners filtered by location</span></li></sub>|

</div>