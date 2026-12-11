# Posts API Reference

Use the Posts API to create, read, update and delete blog posts. This reference documents the Posts resource of [JSONPlaceholder](https://jsonplaceholder.typicode.com), a free public API for testing.

- **Base URL:** `https://jsonplaceholder.typicode.com`
- **Authentication:** none
- **Format:** JSON for requests and responses
- **OpenAPI spec:** [openapi.yaml](openapi.yaml), which you can open in [Swagger Editor](https://editor.swagger.io)
- **Postman collection:** [posts-api.postman_collection.json](posts-api.postman_collection.json)

> **Note:** Write requests return realistic responses, but the server does not save any changes.

## Quick start

Get the first post with one request:

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

Response:

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum..."
}
```

## Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/posts` | List all posts, or filter by user |
| GET | `/posts/{id}` | Get one post |
| POST | `/posts` | Create a post |
| PUT | `/posts/{id}` | Replace a post |
| DELETE | `/posts/{id}` | Delete a post |

## The Post object

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | The unique ID of the post, assigned by the server |
| `userId` | integer | The ID of the user who wrote the post |
| `title` | string | The title of the post |
| `body` | string | The text of the post |

---

### List posts

`GET /posts`

Returns all 100 posts. Add `userId` to return only one user's posts.

**Query parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | integer | No | Returns only the posts by this user (1–10) |

**Example request**

```bash
curl "https://jsonplaceholder.typicode.com/posts?userId=1"
```

**Example response** `200 OK`

```json
[
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit..."
  }
]
```

---

### Get a post

`GET /posts/{id}`

**Path parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | Yes | The ID of the post (1–100) |

**Example request**

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

**Responses**

| Status | Meaning |
| --- | --- |
| `200 OK` | Returns the post |
| `404 Not Found` | No post has this ID. The body is `{}` |

---

### Create a post

`POST /posts`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | Yes | The title of the post |
| `body` | string | Yes | The text of the post |
| `userId` | integer | Yes | The ID of the author |

**Example request**

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json; charset=UTF-8" \
  -d '{"title": "Preparing for your first HBOT session", "body": "Eat a light meal and wear cotton clothing.", "userId": 1}'
```

**Example response** `201 Created`

```json
{
  "title": "Preparing for your first HBOT session",
  "body": "Eat a light meal and wear cotton clothing.",
  "userId": 1,
  "id": 101
}
```

---

### Replace a post

`PUT /posts/{id}`

Replaces every field of the post. Send all fields, not only the ones that change.

**Example request**

```bash
curl -X PUT https://jsonplaceholder.typicode.com/posts/1 \
  -H "Content-Type: application/json; charset=UTF-8" \
  -d '{"id": 1, "title": "Updated title", "body": "Updated body text.", "userId": 1}'
```

**Example response** `200 OK`

```json
{
  "id": 1,
  "title": "Updated title",
  "body": "Updated body text.",
  "userId": 1
}
```

---

### Delete a post

`DELETE /posts/{id}`

**Example request**

```bash
curl -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

**Example response** `200 OK`

```json
{}
```

## Status codes

| Code | Meaning |
| --- | --- |
| `200 OK` | The request succeeded |
| `201 Created` | A new post was created |
| `404 Not Found` | The post does not exist |

## Testing

Every example on this page was tested in Postman. Import [posts-api.postman_collection.json](posts-api.postman_collection.json) to run them yourself. Each request has a test that checks the status code.
