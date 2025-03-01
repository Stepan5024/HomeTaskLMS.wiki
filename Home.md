POST /criteria - принимает критерии оценивания
{
    "criteria_id": 1
     {
     "criteria": "description", 
     "importance": "1-10"
     }
}

POST /exemplars - принимает эталонное дз
{
    {
    "criteria_id" : 1
    "right_answer" : "answer"
    }
}

GET /criteria/{criteria_id}

GET /exemplars/{criteria_id}