### 一、概述
ElasticSearch支持基于地理位置的搜索和聚合分析，地理坐标点（geo-point） 是指地球表面可以用经纬度描述的一个点。地理坐标点可以用来计算两个坐标位置间的距离，或者判断一个点是否在一个区域中。地理坐标点不能被动态映射（dynamic mapping）自动检测，而是需要显式声明对应字段类型为 geo_point。

#### 1.坐标点的表示形式：
*  以半角逗号分割的字符串形式 “lat,lon”；
```
{
  "name":     "Chipotle Mexican Grill",
  "location": "40.715, -74.011"
}
```
* 明确以lat和lon作为属性的对象；
```
{
  "name":     "Pala Pizza",
  "location": {
    "lat":     40.722,
    "lon":    -73.989
  }
}
```
* 数组形式表示 [lon, lat]
```
{
  "name":     "Mini Munchies Pizza",
  "location": [ -73.983, 40.719 ]
}
```

```
注意 : 
可能所有人都至少踩过一次这个坑：地理坐标点用字符串形式表示时是纬度在前，经度在后（”latitude,longitude”），
而数组形式表示时刚好相反，是经度在前，纬度在后（[longitude, latitude]）。其实，在 Elasticesearch 内部，
不管字符串形式还是数组形式，都是纬度在前，经度在后。不过早期为了适配 GeoJSON 的格式规范，调整了数组形式的表示方式。
因此，在使用地理置（geolocation）的路上就出现了这么一个“捕熊器”。专坑那些不了解这个陷阱的使用者。
```

#### 2.支持的空间运算函数
* geo_bounding_box::  `找出落在指定矩形框中的坐标点`
* geo_distance::   `找出与指定位置在给定距离内的点`
* geo_distance_range::   `找出与指定点距离在给定最小距离和最大距离之间的点`
* geo_polygon::   `找出落在多边形中的点。这个过滤器使用代价很大。当你觉得自己需要使用它，最好先看看 geo-shapes（Why？）`


