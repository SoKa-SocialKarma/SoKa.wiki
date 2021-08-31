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
