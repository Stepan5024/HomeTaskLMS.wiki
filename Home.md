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