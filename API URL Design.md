API URL Design


video / clip / edit (list of clips)


/video/<id>/
/video/<slug>/


/video/<id>/?annotation_type=category&annotation_value=imaginary
/video/<id>/?annotation_ids=10,2034,2050,5044,5100


#
# Video Annotations

Parameters:
user=
date=
value=

/api/video/<id>/annotation/?range=all&range_limit=10

/api/video/<id>/annotation/?ids=10,2034,2050,5044,5100

/api/video/<id>/reference/
/api/video/<id>/link/

/api/video/<id>/entity/?type=material-keyword
/api/video/<id>/category/
	list of records: - in, out, value raw, value preprocessed
/api/video/<id>/place/
/api/video/<id>/event/
/api/video/<id>/person/
/api/video/<id>/material-keyword/

/api/video/<id>/narration/
/api/video/<id>/tag/?user=&date=&value=
/api/video/<id>/


#
#

/api/category/<id|value>/  --> Search Result
/api/category/<id|value>/video/  --> Search Result
/api/category/<id|value>/
	list of all videos, clips, documents etc. linked to the category
	{
		class
		id
		text value
		url
		...
	}