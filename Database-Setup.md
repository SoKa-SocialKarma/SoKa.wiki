# Soka - PSQL Database Schema
----


<div align="center" id="users">


## users
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|lastname|TEXT|not null|
|username|VARCHAR(16)|unique not null|
|location|TEXT|not null|
|gender|TEXT||
|radius|INT|defaul 5|
|karma|DECIMAL|default 5|
|image|JSONB||
|badges|BOOLEAN|default false|
|goals|JSONB|not null|
|experience|JSONB||
|availability|JSONB|not null|
|matchRequests|JSONB||
|pendingReview|JSONB||




|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub>radius</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp;radius, constraint :&ensp;<kbd>CHECK (radius >= 0 AND radius <=30)</kbd></span></li></sub>|
|<sub>karma</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp;karma stars, constraint :&ensp;<kbd>CHECK (karma >= 1 AND karma <=5)</kbd></span></li></sub>|
|<sub>image</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp; stored image data in <kbd>JSON image </kbd></span></li></sub>|
|<sub>goals</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp;goals in <kbd>JSON goals </kbd></span></li></sub>|
|<sub>matchRequests</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp;pending match requests from other users in <kbd>JSON matchRequests </kbd></span></li></sub>|
|<sub>pendingReview</sub>|<sub><li><span>&ensp;Stores the&ensp;<kbd>users/:id</kbd>'s&ensp;pending reviews to make in <kbd>JSON pendingReview </kbd></span></li></sub>|
|<sub><img src="https://img.shields.io/badge/JSON-image-blue" /></sub>|<sub><li><span>&ensp;{"name":<kbd>users's name</kbd>,"url":<kbd>https://firebasestorage.googleapis.com/v0/</kbd>,"album":<kbd>users</kbd>}}</span></li></sub>|
|<sub><img src="https://img.shields.io/badge/JSON-goals-blue" /></sub>|<sub><li><span>&ensp;{"goals":<kbd>["Chest","legs","Back", "Arms & Shoulders","Abs","HIIT Cardio","LITT Cardio"]</kbd>}}</span></li></sub>|
|<sub><img src="https://img.shields.io/badge/JSON-matchRequests-blue" /></sub>|<sub><li><span>&ensp;{"matchRequests":<kbd>[1,2]</kbd>,"acceptedMatchesHistory":<kbd>[4,5]</kbd>}}</span></li></sub>|
|<sub><img src="https://img.shields.io/badge/JSON-pendingReview-blue" /></sub>|<sub><li><span>&ensp;{"pending":true,"reviewing":{"id":<kbd>id</kbd>,"username":<kbd>username</kbd>}}</span></li></sub>|



</div>


<br />

<div align="center" id="activities">

## activities
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|is_outdoor|BOOLEAN|not null|
|pairable|BOOLEAN|not null|
|goals|JSONB|not null|


|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub><img src="https://img.shields.io/badge/JSON-goals-blue" /></sub>|<sub><li><span>&ensp;{"goals":<kbd>["Chest","legs","Back", "Arms & Shoulders","Abs","HIIT Cardio","LITT Cardio"]</kbd>}}</span></li></sub>|

</div>

<br />

<div align="center" id="badges">

## badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique|
|badge_name|TEXT|not null|
|image|JSON|not null|
|info|JSONB|not null|

</div>


<br />


<div align="center" id="username_badges">

## username_badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|INT|REFERENCES users (id)|
|username|TEXT|not null|
|badges|JSONB|not null|

|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub>badges</sub>|<sub><li><span>&ensp;Stores a JSON Object {"badges": ["Great Motivator", "Spot On", "Mobility Master"]} </span></li></sub>|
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

<div align="center" id="username_matches">

## username_matches
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|username|VARCHAR(16)|not null|
|matches|JSONB|not null|

|[<sub>Column</sub>](#users)|[<sub>Description</sub>](#users)|
|--|--|
|<sub>matches</sub>|<sub><li><span>&ensp;Stores a JSON Object {"pendingReview":true,"reviewing":"${username}"}</span></li></sub>|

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

