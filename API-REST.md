# API REST

## /api/v1

| URL | GET | POST | PATCH | DELETE |
|---|---|---|---|---|
| /tokens | | X | | |
| /partners | X | X | | |
| /partners/{id} | X | | X | X |
| /partners/{id}/subscriptions | X | X | | |
| /partners/{id}/subscriptions/{id} | X | | X | X |

### [POST] /tokens

| Param | Type |
| --- | --- |
| _username | string |
| _password | string |