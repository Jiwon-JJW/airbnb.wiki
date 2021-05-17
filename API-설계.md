1. 메인 상단 배너 ("GET: /main")

Response
```json
{

"image" : "String" , 
"title1" : "String" , 
"title2" : "String" ,
"title3" : "String"

}
```

2. 가까운 여행지("GET: /main/trip-location")

Response
```json
{

"location" : "String" , 
"image" : "String" , 
"image_name" : "String" , 
"distance" : "String"

}
```

3. 하단 배너(GET: "/main/by-theme")

Response
```json
{
"themes":
   [{
    "title" : "String" ,
    "image_url" : "String"
   }]
}
```

4. 평균 1박 숙박 비용(GET: "/serch/average-price?{$price}checkin={$date}&checkout={$date}") << 생각해보기

Response
```json
{
"price" : "int"
}
```

5. 숙소 List(GET: "/search/")

Request
```json
{
"location" : "String" , 
"check_in" : "date - String" ,
"check_out" : "date - String" ,
"price_min" : "int" ,
"price_max" : "int" ,
"head_count" : "int"
}
```

Response
```json
{
"rooms" : 
  [{
    "image_url" : "String" ,
    "title" : "String" ,
    "is_wishlist" : "boolean" ,
    "price_per_night" : "int" ,
    "total_price" : "int" ,
    "review_count" : "int" ,
    "rating" : "double"
  }]
}
```