# PSQL Database Schema
----


<div align="center" id="users">

<kbd>

## users
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|lastname|TEXT|not null|
|email|VARCHAR(100)|unique|
|username|VARCHAR(16)|not null|
|pw_hsp|VARCHAR(128)|not null|
|location|TEXT|not null|
|gender|TEXT|not null|
|interests|JSON|not null|
|karma|INT2|default 0|
|badges|BOOLEAN|not null|


|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sup>pw_hsp</sup>|<sub><li><span>&ensp;Stores a hashed password <a href="https://medium.com/@berto168/salt-pepper-spice-up-your-hash-b48328caa2af">spiced</a> with salt and pepper</span></li></sub>|
|<sup>karma</sup>|<sub><li><span>&ensp;Stores the karma stars constraint : <kbd>CHECK (karma >= 0 AND karma <=5)</kbd></span></li></sub>|

</kbd>

</div>


<br />

<div align="center" id="activities">

## activities
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|description|TEXT|not null|
|is_outdoor|BOOLEAN|not null|
|pairable|BOOLEAN|not null|

</div>

<br />

<div align="center" id="badges">

## badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique|
|name|TEXT|not null|
|image|TEXT|not null|
|description|JSON|not null|

</div>

<br />


<div align="center" id="meetings_record">

## meetings_record
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|not null|
|date|DATE|not null|
|time|TIMETZ|not null|
|location|TEXT|not null|
|p1_id|INT|not null|
|p2_id|INT|not null|
|covid_safe|BOOLEAN|not null|

</div>

<br />


<div align="center" id="person_badges">

## person_badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|person_id|INT|not null|
|badges|JSON|not null|

</div>

<br />


<div align="center" id="username_friends">

## username_friends
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|username|VARCHAR(16)|not null|
|friends|JSON|not null|

</div>

<br />


<div align="center" id="chats_record">

## chats_record
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|not null|
|p1_id|INT|not null|
|p2_id|INT|not null|
|start_time|TIMESTAMPTZ|not null|
|end_time|TIMESTAMPZ|not null|
|convo_encrypted|JSON|not null|

</div>

