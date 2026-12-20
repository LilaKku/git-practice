# Create a Post

## Endpoint

`POST /posts`

Creates a new post.

## Request Headers

| Header | Value | Description |
|---|---|---|
| Content-Type | application/json | Indicates that the request body is in JSON format. |

## Request Body Fields

| Field | Type | Description |
|---|---|---|
| title | string | The title of the post. |
| body | string | The content of the post. |
| userId | integer | The ID of the post's author. |

## Example Request

```bash
curl -i -X POST \
  -H 'Content-Type: application/json' \
  -d '{"title":"My first post","body":"Hello, world!","userId":1}' \
  https://jsonplaceholder.typicode.com/posts
```

### Command Options

| Option | Description |
|---|---|
| -i | Includes HTTP response headers in the output. |
| -X | Specifies the HTTP request method. |
| -H | Specifies a request header. |
| -d | Sends data in the request body. |

## Example Response

### Response Body

```json
{
  "title": "My first post",
  "body": "Hello, world!",
  "userId": 1,
  "id": 101
}
```

### Response Headers

| Header | Example Value | Description |
|---|---|---|
| Content-Type | application/json; charset=utf-8 | Indicates the response format and character encoding. |
| Location | https://jsonplaceholder.typicode.com/posts/101 | Indicates the URL of the newly created resource. |

### Response Fields

| Field | Type | Description |
|---|---|---|
| title | string | The title of the post. |
| body | string | The content of the post. |
| userId | integer | The ID of the post's author. |
| id | integer | The ID of the newly created post. |

## Response Status Codes

| Status Code | Description |
|---|---|
| 201 Created | The request was successfully processed and a new post was created. |

> **Note:** JSONPlaceholder simulates post creation. Newly created posts are not actually stored on the server.
