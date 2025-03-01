POST /criteria - принимает критерии оценивания
{
 "course_id": 1,
 "lesson_id": 1
    "criterias": [
     "criteria" :{
     "id": 1
     "criteria_text": "description", 
     "importance": "1-10"
     }
    ]
}

POST /exemplars - принимает эталонное дз
{   
    "course_id": 1
    "lesson_id": 1
    "exemplars": [
    "exemplar" :{
    "id": 1
    "criteria_id" : 1
    "right_answer" : "answer"
    }
    ]
}

GET /criteria/{criteria_id}

GET /exemplars/{criteria_id}

POST /upload_homework/
content_type: "video/mp4"

return answer

answer = 
{
result:[
 "criteria_id": 1
 "explanation": text
 "rate": 1-10
]
stats:
[
"criteria_id": 1
"progress_text": 
"improvements": "text"
"degradation": "text"
"error_repeat": "text"
]
steps:
[
"criteria_id": 1
"steps_to_improve": text
]
}