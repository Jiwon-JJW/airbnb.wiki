1. 메인 (GET: `/index`)

Response
```json
{
	"mainImage": {
		"mainImageViewURL": "String",
		"mainImageVIewTitle": "String",
		"mainImageViewSubTitle": "String",
		"buttonTitle": "String"
	},
	"location": [{
			"imageURL": "String",
			"name": "String",
			"distance": "String"    -> distance를 정할 기준 위치가 모호하다
		},
		{
			"imageURL": "String",
			"name": "String",
			"distance": "String"
		},
		{
			"imageURL": "String",
			"name": "String",
			"distance": "String"
		}
	],
	"CollectionAnywhereImage": [{
			"regionImageURL": "String",
			"region": "String",
			"distance": "String"
		},
		{
			"regionImageURL": "String",
			"region": "String",
			"distance": "String"
		}
	]
}
```

2. 숙소 List(GET: `/search`)

Request
- 필요한 값: location, check in&out date, price range, headcount
  - 쿼리스트링 값: locationId, checkIn, checkOut, minPrice, maxPrice, adult, children, infant
  - `/search?locationId=1&checkin=2021-06-04&checkout=2021-07-04&minPrice=10000&maxPrice=1000000&adult=2&children=1`

Response
```json
{
	"averagePrice": "int",
	"numberOfRooms": [0, 1, 0, 2, 4, 6, 8, 4, 2, 1],
	"rooms": [{
                 "roomId" : "Long",
		"image_url": "String",
		"title": "String",
		"bookmark": "boolean",
		"price_per_night": "int",
		"total_price": "int",
		"review_count": "int",
		"rating": "double"
	},
        {
                 "roomId" : "Long",
		"image_url": "String",
		"title": "String",
		"bookmark": "boolean",
		"price_per_night": "int",
		"total_price": "int",
		"review_count": "int",
		"rating": "double"
	},
        {
                 "roomId" : "Long",
		"image_url": "String",
		"title": "String",
		"bookmark": "boolean",
		"price_per_night": "int",
		"total_price": "int",
		"review_count": "int",
		"rating": "double"
	}]
}
```

3. 숙소 상세 페이지 (GET `/rooms/{roomId}`)

```json
{
	"roomImage": ["url1", "url2", "url3"],
	"room": {
		"name": "String",
		"description": "String",
		"location": "String",
		"host": {
			"name": "String",
			"image": "String"
		},
		"type": "String",
		"bed_count": "int",
		"bath_cont": "int",
		"max_occupancy": 5,
		"rating": "double",
		"reviewCount": "int",
		"pricePerNight": "int",
		"cleaningFee": "int",
		"latitude": "int",
		"longtitude": "int",
		"occupied_date": [20210624, 20210625, 20210626]
	}
}
```

4. 예약하기 (POST `/rooms/reservation/{roomId}/{userId}`)

REQUEST BODY
```json
{
	"checkin" : "String",
	"checkout" : "String",
	"totalPrice" : "int"
}
```

5. 에약 조회 (GET `/reservations`)

```json
{
	"reservations" : [{
		"reservationId" : "Long",
		"image" : "String",
		"checkin" : "String",
		"checkout" : "String",
		"location" : "String",
		"name" : "String"
	},
	{
		"reservationId" : "Long",
		"image" : "String",
		"checkin" : "String",
		"checkout" : "String",
		"location" : "String",
		"name" : "String"
	}]
}
```

6. 예약 상세 조회 (GET `/reservations/{reservationId}`)

```json
{
	"name" : "String",
	"location" : "String",
	"images" : "String",
	"check_in_date" : "String",
	"check_out_date" : "String",
	"host_name" : "String",
	"totalPrice" : "int",
	"guest_count" : "int"
}
```


7. 예약 취소 (DELETE `/reservations/{reservationId}`)

성공 시 200대 코드 반환

8. 위시리스트 조회 (GET `/wishlist`)

```json
{
	"rooms": [{
                 "roomId" : "Long",
		"image_url": "String",
		"title": "String",
		"bookmark": "boolean",
		"price_per_night": "int",
		"total_price": "int",
		"review_count": "int",
		"rating": "double"
	},
        {
                 "roomId" : "Long",
		"image_url": "String",
		"title": "String",
		"bookmark": "boolean",
		"price_per_night": "int",
		"total_price": "int",
		"review_count": "int",
		"rating": "double"
	},
        {
                 "roomId" : "Long",
		"image_url": "String",
		"title": "String",
		"bookmark": "boolean",
		"price_per_night": "int",
		"total_price": "int",
		"review_count": "int",
		"rating": "double"
	}]
}
```