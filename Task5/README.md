# Task 5 - Проектирование GraphQL API для client-info

## 1. Анализ существующего REST API

В Swagger-контракте есть три операции чтения.

### 1.1. Получение карточки клиента
`GET /clients/{id}`

Возвращает объект `Client`:
- `id`
- `name`
- `age`

### 1.2. Получение документов клиента
`GET /clients/{id}/documents`

Возвращает массив `Document`:
- `id`
- `type`
- `number`
- `issueDate`
- `expiryDate`

### 1.3. Получение родственников клиента
`GET /clients/{id}/relatives`

Возвращает массив `Relative`:
- `id`
- `relationType`
- `name`
- `age`

## 2. Ключевые сущности

Из существующего REST API выделяются три основные сущности:

- `Client`
- `Document`
- `Relative`

При этом `Document` и `Relative` логически являются связанными объектами клиента, а не самостоятельными корневыми агрегатами в рамках поставленной задачи.

## 3. Проблема текущего REST-подхода

Сейчас потребитель должен делать несколько отдельных вызовов, если в одном сценарии ему нужны:
- базовые данные клиента,
- документы,
- родственники.

Это приводит к следующим проблемам:
- растёт число HTTP-запросов;
- увеличивается RPS на `client-info`;
- возрастает latency на стороне web и `core-app`;
- появляются лишние round-trip;
- поддерживается большое количество ресурсов под разные комбинации данных.

## 4. Как правильно спроектировать GraphQL для этого кейса

В этой задаче не нужно переносить каждый REST endpoint в отдельный root query.  
Это снова оставило бы REST-мышление внутри GraphQL.

Правильнее построить схему вокруг основной сущности `Client`:

- в `Query` оставить один основной запрос:
  - `client(id: ID!): Client`
- связанные данные сделать вложенными полями:
  - `Client.documents`
  - `Client.relatives`

Такой подход лучше соответствует задаче, потому что:
- потребитель сам выбирает только нужные поля;
- документы и родственников можно получить в одном запросе с карточкой клиента;
- устраняется дублирование контракта;
- снижается количество вызовов к сервису.

## 5. Итоговая GraphQL-схема

### Root Query
- `client(id: ID!): Client`

### Types
- `Client`
- `Document`
- `Relative`

### Relationships
- `Client.documents: [Document!]!`
- `Client.relatives: [Relative!]!`

## 6. Соответствие REST и GraphQL

### Было в REST
- `GET /clients/{id}`
- `GET /clients/{id}/documents`
- `GET /clients/{id}/relatives`

### Стало в GraphQL
Все эти сценарии покрываются через один query `client(id)` и выбор нужных полей.

## 7. Примеры GraphQL-запросов

### Только карточка клиента
```graphql
query {
  client(id: "123") {
    id
    name
    age
  }
}
```

### Только документы клиента
```graphql
query {
  client(id: "123") {
    documents {
      id
      type
      number
    }
  }
}
```

### Только родственники клиента
```graphql
query {
  client(id: "123") {
    relatives {
      id
      relationType
      name
      age
    }
  }
}
```

### Карточка клиента вместе с документами и родственниками
```graphql
query {
  client(id: "123") {
    id
    name
    age
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
    relatives {
      id
      relationType
      name
      age
    }
  }
}
```