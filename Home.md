# POST /api/v1/courses/{course_id}/lessons/{lesson_id}/criteria

Данный API предназначен для отправки критериев оценивания, привязанных к конкретному курсу и уроку.

## Пример запроса

```json
POST /criteria
Content-Type: application/json

{
  "criteria": [
    {
      "type": "text",
      "description": "Использование терминов Agile",
      "validation_rules": [
        {
          "type": "keyword_check",
          "weight": 0.4,
          "params": {
            "keywords": ["спринт", "бэклог", "стейкхолдер"],
            "min_count": 4
          }
        },
        {
          "type": "grammar_check",
          "weight": 0.3,
          "params": {
            "level": "C1",
            "ignore_typos": true
          }
        },
        {
          "type": "structure_match",
          "weight": 0.3,
          "params": {
            "sections": ["intro", "body", "conclusion"]
          }
        }
      ]
    },
    {
      "type": "video",
      "description": "Уверенная подача",
      "validation_rules": [
        {
          "type": "posture_check",
          "weight": 0.4,
          "params": {
            "allowed_postures": ["confident", "open_gestures"]
          }
        },
        {
          "type": "emotion_detection",
          "weight": 0.3,
          "params": {
            "required_emotions": ["calm", "positive"]
          }
        },
        {
          "type": "speech_pace",
          "weight": 0.3,
          "params": {
            "min_wpm": 100,
            "max_wpm": 150
          }
        }
      ]
    }
  ]
}

```

Response
```json

{
  "lesson_id": 1,
  "course_id": 1,
  "created_criteria_id": 2,
}

```


# Описание полей
# Возможные значения "type" в "criteria"

| Тип (type) | Формат контента | Описание                                      |
|------------|-----------------|-----------------------------------------------|
| **text**   | Текст           | Критерии для текстовых ответов, эссе, документов. |
| **audio**  | Аудио           | Критерии для аудиофайлов, голосовых сообщений, дикторской речи. |
| **video**  | Видео           | Критерии для видеопрезентаций, записей выступлений, интервью. |

# Типы правил (validation_type)

Каждое правило имеет тип и параметры, специфичные для этого типа.

| Тип правила         | Формат задания | Описание                                      | Пример параметров                                      |
|---------------------|----------------|-----------------------------------------------|-------------------------------------------------------|
| **keyword_check**    | Текст/Аудио    | Проверка ключевых слов/фраз                   | `{"keywords": ["стратегия"], "min_count": 3}`         |
| **grammar_check**    | Текст          | Проверка грамматики                           | `{"level": "C1", "ignore_typos": true}`               |
| **pronunciation_score** | Аудио       | Оценка произношения                           | `{"min_score": 7.5, "reference_accent": "ru-central"}`|
| **speech_pace**      | Аудио          | Темп речи (слова в минуту)                    | `{"min_wpm": 100, "max_wpm": 150}`                    |
| **filler_words**     | Аудио          | Допустимое количество слов-паразитов          | `{"max_count": 2}`                                    |
| **posture_check**    | Видео          | Анализ позы                                   | `{"allowed_postures": ["confident", "neutral"]}`      |
| **emotion_detection**| Видео          | Проверка эмоций                               | `{"required_emotions": ["calm", "positive"]}`         |
| **duration_check**   | Видео/Аудио    | Ограничение по длительности                   | `{"min_sec": 30, "max_sec": 180}`                     |
| **structure_match**  | Текст          | Соответствие структуре (введение, аргументы, вывод) | `{"sections": ["intro", "body", "conclusion"]}`   |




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