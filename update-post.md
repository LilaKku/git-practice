# Update a Post

## Overview

You can update existing posts using two HTTP methods: `PUT` and `PATCH`.

## PUT vs. PATCH

| Method | Description | Example Use Case |
|---|---|---|
| PUT | Replaces the entire post. | Replace all post data. |
| PATCH | Partially updates the post. | Update only the post title. |

## Replace a Post (PUT)

### Endpoint

`PUT /posts/{id}`

### Path Parameters

| Parameter | Type | Description |
|---|---|---|
| `id` | integer | The ID of the post to be updated. |

### Request Headers

| Header | Value | Description |
|---|---|---|
| `Content-Type` | `application/json` | Indicates that the request body is in JSON format. |

### Request Body Fields

| Field | Type | Description |
|---|---|---|
| `title` | string | The title of the post. |
| `body` | string | The body of the post. |
| `userId` | integer | The ID of the author of the post. |

### Example Request

```bash
curl -i -X PUT \
  -H 'Content-Type: application/json' \
  -d '{"title":"Updated title","body":"Updated content","userId":1}' \
  https://jsonplaceholder.typicode.com/posts/1
```

### Example Response

HTTP Status Code: `200 OK`

#### Response Body

```json
{
  "title": "Updated title",
  "body": "Updated content",
  "userId": 1,
  "id": 1
}
```

#### Response Headers

| Header | Value | Description |
|---|---|---|
| `Content-Type` | `application/json; charset=utf-8` | Indicates that the response body is in JSON format and encoded in UTF-8. |

#### Response Fields

| Field | Type | Description |
|---|---|---|
| `title` | string | The updated title. |
| `body` | string | The updated body. |
| `userId` | integer | The ID of the author. |
| `id` | integer | The ID of the updated post. |

### Response Status Codes

| Status Code | Description |
|---|---|
| `200 OK` | The post has been successfully replaced. |

## Partially Update a Post (PATCH)

### Endpoint

`PATCH /posts/{id}`

### Path Parameters

| Parameter | Type | Description |
|---|---|---|
| `id` | integer | The ID of the post to be updated. |

### Request Headers

| Header | Value | Description |
|---|---|---|
| `Content-Type` | `application/json` | Indicates that the request body is in JSON format. |

### Request Body Fields

Include only the fields you want to update in the request body.

| Field | Type | Description |
|---|---|---|
| `title` | string | The title of the post. |
| `body` | string | The body of the post. |
| `userId` | integer | The ID of the author of the post. |

### Example Request

```bash
curl -i -X PATCH \
  -H 'Content-Type: application/json' \
  -d '{"title":"Updated title"}' \
  https://jsonplaceholder.typicode.com/posts/1
```

### Example Response

HTTP Status Code: `200 OK`

#### Response Body

```json
{
  "userId": 1,
  "id": 1,
  "title": "Updated title",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```

#### Response Headers

| Header | Value | Description |
|---|---|---|
| `Content-Type` | `application/json; charset=utf-8` | Indicates that the response body is in JSON format and encoded in UTF-8. |

#### Response Fields

Fields not included in the request body retain their original values.

| Field | Type | Description |
|---|---|---|
| `title` | string | The title of the post. |
| `body` | string | The body of the post. |
| `userId` | integer | The ID of the author. |
| `id` | integer | The ID of the updated post. |

### Response Status Codes

| Status Code | Description |
|---|---|
| `200 OK` | The post has been successfully updated. |

## Command Options

| Option | Description |
|---|---|
| `-i` | Includes response headers in the output. |
| `-X` | Specifies the HTTP method to use. |
| `-H` | Specifies a request header. |
| `-d` | Sends data in the request body. |

## Limitations

JSONPlaceholder simulates updating posts and does not persist the changes.

Subsequent GET requests return the original post data rather than the updated data.
