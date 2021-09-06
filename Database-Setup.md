# Soka - PSQL Database Schema
----


<div align="center" id="users">


## users
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|lastname|TEXT|not null|
|email|VARCHAR(100)|unique|
|username|VARCHAR(16)|unique|
|pw_hsp|VARCHAR(64)|not null|
|location|TEXT|not null|
|gender|TEXT|not null|
|image|TEXT|not null|
|radius|INT|not null|
|experience|JSONB|not null|
|availability|JSONB|not null|
|interests|JSONB|not null|
|requests|JSONB|not null|
|goals|JSONB|not null|
|karma|INT2|default 5|
|badges|BOOLEAN|not null|


|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub>requests</sub>|<sub><li><span>&ensp;Stores the pending friend/match requests from other users</span></li></sub>|
|<sub>goals</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp;goals in JSON format</span></li></sub>|
|<sub>pw_hsp</sub>|<sub><li><span>&ensp;Stores a hashed password <a href="https://medium.com/@berto168/salt-pepper-spice-up-your-hash-b48328caa2af">spiced</a> with salt and pepper using <a href="https://github.com/P-H-C/phc-winner-argon2">Argon2</a> <a href="https://github.com/antelle/argon2-browser">- Browser</a></span></li></sub>|
|<sub>karma</sub>|<sub><li><span>&ensp;Stores the karma stars constraint :&ensp;<kbd>CHECK (karma >= 1 AND karma <=5)</kbd></span></li></sub>|


</div>


<br />

<div align="center" id="activities">

## activities
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|data|JSONB|not null|
|is_outdoor|BOOLEAN|not null|
|pairable|BOOLEAN|not null|


|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub>data</sub>|<sub><li><span>&ensp;Stores a JSON Object {"description": "...", "endurance": 9.63, "equipment": "Bicycle"} </span></li></sub>|

</div>

<br />

<div align="center" id="badges">

## badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique|
|badge_name|TEXT|not null|
|image|TEXT|not null|
|description|JSONB|not null|

</div>


<br />


<div align="center" id="person_badges">

## person_badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|person_id|INT|not null|
|badges|JSONB|not null|

|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub>badges</sub>|<sub><li><span>&ensp;Stores a JSON Object {"badges": ["Spot Master", "MealPrep Sensei", "Tips G.O.A.T"], "badgesCount": [2,1,1]} </span></li></sub>|
</div>

<br />


<div align="center" id="username_friends">

## username_friends
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|username|VARCHAR(16)|not null|
|friends|JSONB|not null|

</div>

<br />


<div align="center" id="chats_record">

## chats_record
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|p1_id|INT|not null|
|p2_id|INT|not null|
|start_time|TIMESTAMPTZ|not null|
|end_time|TIMESTAMPZ|not null|
|convo_encrypted|JSONB|not null|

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

