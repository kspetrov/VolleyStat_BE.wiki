
# VolleyStat_ REST_API v1.0.0

Рестовое апи для получения данных на отображение

- [Teams](#teams)
	- [Получение всех команд](#получение-всех-команд)
	


# Teams

## Получение всех команд



	GET /api/v1/teams


### Examples

Example usage:

```
http://localhost:3000/api/v1/teams
```

### Success Response

Success-Response:

```
HTTP/1.1 200 OK
[{"id":1,"name":"Барсы"},{"id":2,"name":"ХЗ"}]
```
### Error Response

Response (example):

```
HTTP/1.1 503 Internal Server Error
{"error": "Текст ошибки"}
```

