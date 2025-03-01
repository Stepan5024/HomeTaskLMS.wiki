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

```json
POST /api/v1/courses/{course_id}/lessons/{lesson_id}/exemplars
Content-Type: application/json
{
  "exemplars": [
    {
      "criteria_id": 1,
      "type": "text",
      "model_answer": "Пример корректного текстового ответа для данного критерия.",
      "instructions": "Ответ должен содержать четкое введение, основную часть и заключение. Обязательно использовать ключевые термины: sprint, backlog, stakeholder, а также демонстрировать глубокий анализ темы."
    },
    {
      "criteria_id": 2,
      "type": "video",
      "model_answer": "https://example.com/video/exemplar.mp4",
      "instructions": "Видео должно демонстрировать уверенную подачу, правильную осанку и адекватное использование жестов. Рекомендуется снимать в хорошем освещении и на нейтральном фоне, чтобы внимание было сконцентрировано на говорящем."
    },
    {
      "criteria_id": 3,
      "type": "audio",
      "model_answer": "https://example.com/audio/exemplar.mp3",
      "instructions": "Аудиозапись должна иметь четкую дикцию, соответствовать требуемой скорости речи (100-150 слов в минуту) и минимизировать использование слов-паразитов. Обратите внимание на интонацию и ритм."
    }
  ]
}

```

# Видео
**POST api/v1/homework/upload/video

**Content-Type:** `video/mp4`

**Пример запроса:**
```json
{
  "file": "video_file.mp4",
  "lesson_id": 123,
  "course_id": 456
}

Response
```json
{
  "status": "success",
  "message": "Video uploaded successfully",
  "file_path": "/uploads/video_file.mp4",
  "lesson_id": 123,
  "course_id": 456
}
```



#### 2. Загрузка аудио
**POST api/v1/homework/upload/audio
**Content-Type:** `audio/mpeg`

**Пример запроса:**
```json
{
  "file": "audio_file.mp3",
  "lesson_id": 123,
  "course_id": 456
}
```

Response 
```json
{
  "status": "success",
  "message": "Audio uploaded successfully",
  "file_path": "/uploads/audio_file.mp3",
  "lesson_id": 123,
  "course_id": 456
}
```

#### 3. Загрузка текста
```markdown
**POST api/v1/homework/upload/text

**Content-Type:** `text/plain`

**Пример запроса:**
```json
{
  "file": "text_file.txt",
  "lesson_id": 123,
  "course_id": 456
}
```

Response
```json
{
  "status": "success",
  "message": "Text uploaded successfully",
  "file_path": "/uploads/text_file.txt",
  "lesson_id": 123,
  "course_id": 456
}
```

#### 3. Загрузка всего на свете
```markdown
**POST api/v1/homework/upload/multi

**Content-Type:** `multipart/form-data`

**Пример запроса:**
```json
{
  "file": "text_file.docx",
  "lesson_id": 123,
  "course_id": 456
}
```

Response
```json
{
  "status": "success",
  "message": "Text uploaded successfully",
  "file_path": "/uploads/text_file.docx",
  "lesson_id": 123,
  "course_id": 456
}
```

Response

```json
{
  "result": [
    {
      "criteria_id": 1,
      "explanation": "Текст содержит 2 из 3 требуемых ключевых слов. Грамматика соответствует уровню C1. Структура текста включает введение, основную часть и заключение.",
      "rate": 8,
      "max_rate": 10
    },
    {
      "criteria_id": 2,
      "explanation": "Поза говорящего соответствует требованиям, но эмоции недостаточно позитивные. Темп речи в пределах нормы.",
      "rate": 6,
      "max_rate": 10
    }
  ],
  "stats": [
    {
      "criteria_id": 1,
      "progress_text": "Хорошо, но можно улучшить использование терминов.",
      "improvements": "Добавьте больше ключевых слов, таких как 'стейкхолдер'.",
      "degradation": "Нет значительных ухудшений.",
      "error_repeat": "Повторяющиеся ошибки: недостаток ключевых слов."
    },
    {
      "criteria_id": 2,
      "progress_text": "Средний уровень уверенности.",
      "improvements": "Попробуйте использовать более открытые жесты.",
      "degradation": "Эмоции недостаточно позитивные.",
      "error_repeat": "Повторяющиеся ошибки: недостаток позитивных эмоций."
    }
  ],
  "steps": [
    {
      "criteria_id": 1,
      "steps_to_improve": "1. Добавьте больше ключевых слов. 2. Проверьте структуру текста."
    },
    {
      "criteria_id": 2,
      "steps_to_improve": "1. Практикуйте уверенную позу. 2. Работайте над выражением позитивных эмоций."
    }
  ]
}
```



--- 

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