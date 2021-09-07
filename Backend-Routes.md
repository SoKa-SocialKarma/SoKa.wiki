# Backend Routes Table



<div align="center" id="be-routes">

|HTTP Method|Controller|Action|URL|
|:---------:|:--------:|:----:|:-:|
|GET|Users|SHOW|/users|
|POST|Users|CREATE|/users|
|GET|Users|SHOW|/users/:id/karma|
|GET|Users|SHOW|/users/:id|
|PUT|Users|UPDATE|/users/:id|
|DELETE|Users|DESTROY|/users|
|GET|Feed|SHOW|/users/:id/feed|
|GET|Feed|SHOW|/users/:id/feed/availability|
|GET|Feed|SHOW|/users/:id/feed/location|
|GET|Feed|SHOW|/users/:id/feed/radius|
|GET|Feed|SHOW|/users/:id/feed/goals|
|GET|Feed|SHOW|/users/:id/feed/friends|
|GET|Feed|SHOW|/users/:id/feed/matches|



|[<sub>Method & Endpoint</sub>](#be-routes)|[<sub>Description</sub>](#be-routes)|
|--|--|
|<sup>GET `/users/:id/karma`</sup>|<sub><li><span>&ensp;Returns the current Karma of <kbd>users/:id</kbd> using a data visualization chart </span></li></sub>|
|<sup>GET `/users/:id/feed`</sup>|<sub><li><span>&ensp;Returns the matching proposal based on <kbd>users/:id</kbd>'s questionary input</span></li></sub>|
|<sup>GET `/users/:id/feed/friends`</sup>|<sub><li><span>&ensp;Returns the <kbd>users/:id</kbd>'s friends</span></li></sub>|
|<sup>GET `/users/:id/feed/location`</sup>|<sub><li><span>&ensp;Returns the <kbd>users/:id</kbd>'s potential partners filtered by location</span></li></sub>|

</div>