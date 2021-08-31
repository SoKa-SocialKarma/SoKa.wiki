# PSQL Database Schema

<div align="center">

## users
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|lastname|TEXT|not null|
|email|VARCHAR(100)|unique|
|username|VARCHAR(16)|not null|
|pw_hsp|VARCHAR(16)|not null|
|location|TEXT|not null|
|gender|TEXT|not null|
|karma|INT2|default 0|
|badges|BOOLEAN|not null|


|[<sub>name</sub>]()|[<sub>Description</sub>]()|
|--|--|
|<sup>pw_hsp</sup>|<sub><li><span>&ensp;Password Hashed with salt and pepper</span></li></sub>|
|<sup>karma</sup>|<sub><ul><li><span>&ensp;Karma Stars <li>CHECK (karma >= 0 AND karma <=5)</li></span></li></ul></sub>|

</div>

----
## activities
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL PRIMARY KEY|unique not null|
|name|TEXT|not null|
|description|TEXT|not null|
|is_outdoor|BOOLEAN|not null|
|pairable|BOOLEAN|not null|


## badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL ID|unique|
|name|TEXT|not null|
|image|TEXT|not null|


## meetings_record
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL ID|not null|
|date|DATE|not null|
|time|TIMETZ|not null|
|location|TEXT|not null|
|p1_id|INT|not null|
|p2_id|INT|not null|
|covid-safe|BOOLEAN|not null|

##person_badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|person_id|INT|not null|
|badges|JSON|not null|

##chats_record
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL ID|not null|
|p1_id|INT|not null|
|p2_id|INT|not null|
|start_time|TIMESTAMPTZ|not null|









