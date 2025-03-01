POST /criteria - принимает критерии оценивания
{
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