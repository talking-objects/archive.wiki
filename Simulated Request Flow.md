Simulated Response/Request Flow 

/video/<id>/
	response: HTML of page with video player, video id as JS variable

Variant 1:

/api/video/<id>/annotation/types/
	-> all available annotation types for video, here 
	response: {'category', 'place'}
/api/video/<id>/annotation/category/
	response: [
		{class: "annotation", type: "category", id: 14, in: "1:00:13", out: "1:00:14", value: "imaginary", category_id: 1},
		{class: "annotation", type: "category", id: 15, in: "1:10:13", out: "1:10:14", value: "imaginary", category_id: 1},
		{class: "annotation", type: "category", id: 16, in: "1:20:13", out: "1:20:14", value: "imaginary", category_id: 1},
		{class: "annotation", type: "category", id: 17, in: "1:30:13", out: "1:30:14", value: "imaginary", category_id: 1},
	]
/api/video/<id>/annotation/place/
	response: [
		{class: "annotation", type: "place", id: 10, in: "1:00:13", out: "1:00:14", value: "rom", place_id: 1},
		{class: "annotation", type: "place", id: 11, in: "1:10:13", out: "1:10:14", value: "paris", place_id: 2},
		{class: "annotation", type: "place", id: 12, in: "1:20:13", out: "1:20:14", value: "seoul", place_id: 3},
		{class: "annotation", type: "place", id: 13, in: "1:30:13", out: "1:30:14", value: "nairobi", place_id: 4},
	]

Variant 2:

/api/video/<id>/annotation/?range=all
	response:
	{
		'category': [
			{class: "annotation", type: "category", id: 14, in: "1:00:13", out: "1:00:14", value: "imaginary", category_id: 1},
			{class: "annotation", type: "category", id: 15, in: "1:10:13", out: "1:10:14", value: "imaginary", category_id: 1},
			{class: "annotation", type: "category", id: 16, in: "1:20:13", out: "1:20:14", value: "imaginary", category_id: 1},
			{class: "annotation", type: "category", id: 17, in: "1:30:13", out: "1:30:14", value: "imaginary", category_id: 1},
		],
		'place': [
			{class: "annotation", type: "place", id: 10, in: "1:00:13", out: "1:00:14", value: "rom", place_id: 1},
			{class: "annotation", type: "place", id: 11, in: "1:10:13", out: "1:10:14", value: "paris", place_id: 2},
			{class: "annotation", type: "place", id: 12, in: "1:20:13", out: "1:20:14", value: "seoul", place_id: 3},
			{class: "annotation", type: "place", id: 13, in: "1:30:13", out: "1:30:14", value: "nairobi", place_id: 4},
		]
	}
