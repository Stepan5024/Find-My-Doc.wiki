## 1. Запрос на добавление документов в базу

**Механика:** Пользователь загрузил файлы в разделы "Загрузите оригинал" и "Загрузите копию" и нажал на кнопку "проверить на плагиат"

**Метод:** POST

**Описание:** пользователь загружает 2 файла, они помещаются в базу MongoDB. Скрипт проверяет, есть ли файлы в базе по контрольной сумме. Если нет - загружает в базу, если есть - ничего не делает.

**Request:**
```
{
  "user_id": "12345",  // Unique identifier for the user
  "files": [
    {
      "filename": "original_document.pdf",
      "file_type": "pdf",
      "content": "Base64-encoded-string-or-file-path",  // Base64 encoded file or path to file
      "is_original": true  // Indicates if this is the original file
    },
    {
      "filename": "copy_document.pdf",
      "file_type": "pdf",
      "content": "Base64-encoded-string-or-file-path",  // Base64 encoded file or path to file
      "is_original": false  // Indicates if this is the copy file
    }
  ]
}
```

**Response**: 
```
{
  "status": "success",
  "message": "Документы успешно загружены", 
  "document_ids": {
    "original": "65a1b2c3d4e5f6a7b8c9d0e1",  // MongoDB ObjectId of the original file
    "copy": "65a1b2c3d4e5f6a7b8c9d0e2"       // MongoDB ObjectId of the copy file
  },
  "user_id": "12345",  // User ID from the request
  "metadata": {
    "original_filename": "original_document.pdf",
    "copy_filename": "copy_document.pdf"
  }
}
```

## 2. Запрос к OCR-пайплайну

**Механика:** id загруженных (либо уже имеющихся) файлов приходят к OCR пайплайну 

**Метод:** GET

**Описание:** на эндпоинт OCR поступают 2 id файлов - оригинал и копия. Файлы загружаются из базы вместе с метаданными (в том числе тип). Если тип word, используем код для извлечения ворда, иначе подаем на OCR. После OCR пропускаем через модель по исправлению ошибок и модель для выделения именованных сущностей (предлагаю все разместить в одном контейнере) 

**Request:**
```
{
  "document_ids": {
    "original": "65a1b2c3d4e5f6a7b8c9d0e1",  // MongoDB ObjectId of the original file
    "copy": "65a1b2c3d4e5f6a7b8c9d0e2"       // MongoDB ObjectId of the copy file
  },
}
```
Ответ на сервис по аналитикам:\
**Response:**
```
{
  "named_entities": {
    "original": ["ФИО", "сумма", "дата"],
    "copy": ["ФИО", "сумма", "дата"]
  },
  "values": {
    "original": ["Иванов И.И", "1000 руб", "07.03.2025"],
    "copy": ["Иванов И.И", "1000 р", "06.03.2025"],
  }
}
```
Ответ на фронтенд (для скачивания текстов):\
**Response:**
```
{
  "text_original": {
      "какой-то текст 1"
  },
  "text_copy": {
      "какой-то текст 2"
  }
}
```

## 3. Запрос к сервису аналитики текстов

**Механика:** выделенные именованные сущности поступают на сервис аналитики

**Метод:** GET

**Описание:** выделенные именованные сущности поступают на сервис аналитики, где определяется степень схожести текстов и различные показатели

**Request:**
```
{
  "named_entities": {
    "original": ["ФИО", "сумма", "дата"],
    "copy": ["ФИО", "сумма", "дата"]
  },
  "values": {
    "original": ["Иванов И.И", "1000 руб", "07.03.2025"],
    "copy": ["Иванов И.И", "1000 р", "06.03.2025"],
  }
}
```

**Response:**
```
{
   "similarity_metric": 0.98, //метрика схожести
   "summary": {
      "short": "в тексте присутствуют критические изменения", //короткое саммари
      "full": "в текстах есть много отличий, рекомендуем поменять и тд", //полное заключение и рекомендации
   },
   "statuses": ["critical", "critical"], //статусы всех изменений
   "fragments": {
      "original": ["", ""],
      "copy": ["", ""]
   }, //фрагменты с различиями, оригинал и копия
   "types": ["изменение суммы", "изменение даты"], //типы изменений
   
}
```

**Описание:** возвращаем всю аналитику по документам, чтобы собрать таблицу "аналитика изменений" на фронтенде по столбикам + отобразить другую информацию