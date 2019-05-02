CREATE TABLE "public"."od_trip_geom_2" (

"id" SERIAL primary key comment '主键，自增长',

"card" varchar(12) COLLATE "default" NOT NULL comment '卡号',

"swip_time" timestamp(6) comment '刷卡时间',

"station" geometry comment '刷卡时位置点，Point',

"mode" char(6) comment '交通类型，B表示公交车，T表示地铁',

"station_code" varchar(12) comment '站点码',

"label" int2 comment '刷卡类型标记，0表示上车刷卡，1表示下车刷卡',

) WITH (OIDS=FALSE);


### 说明：
1. 每次刷卡事件保存一条记录，通过空间类分析人的活动范围；

```
CREATE TABLE "public"."od_trip_geom_2" (
"id" SERIAL primary key comment '主键，自增长',
"card" varchar(12) COLLATE "default" NOT NULL comment '卡号',
"swip_time" timestamp(6) comment '刷卡时间',
"station" geometry comment '刷卡时位置点，Point',
"mode" char(6) comment '交通类型，B表示公交车，T表示地铁',
"station_code" varchar(12) comment '站点码',
"label" int2 comment '刷卡类型标记，0表示上车刷卡，1表示下车刷卡',
) WITH (OIDS=FALSE);
```