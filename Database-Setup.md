# PSQL Database Schema

## users
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL ID|unique not null|
|name|TEXT|not null|
|lastname|TEXT|not null|
|email|VARCHAR(100)|unique|
|username|TEXT|not null|
|pw_hsp|TEXT|not null|
|location|TEXT|not null|
|gender|TEXT|not null|
|karma|INT|default 0|


## activities
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL ID|unique not null|
|name|TEXT|not null|
|description|TEXT|not null|
|is_outdoor|BOOLEAN|not null|
|pair_friendly|BOOLEAN|not null|


## karma_badges
|Column Name|Datatype|Constrains|
|:---------:|:------:|:--------:|
|id|SERIAL ID|unique|
|points|INT|not null default 0|
|name|TEXT|not null|
|image|TEXT|not null|












