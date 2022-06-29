## POST /cards
Create a new card.

Expected request body JSON: {"message": string, "board_id": int}

Expected response code: 201 Created

Expected response: {"New card #<card_id> successfully created"}

Error responses:

|Error|Response JSON|Meaning|
|---|---|---|
|400 Bad Request| {"msg": "Invalid data: Missing <missing element>"}|The request body is invalid; a required element is missing. Check request body includes board_id, message|
|400 Bad Request| {"msg": "Invalid Board ID <board_id>."}| The board ID provided in the request is an invalid format. Int required.|
|404 Not Found| {"msg": "Board ID <board_id> does not exist." | The board ID provided in the request is not present in the database. |
   
## GET /cards/board/<board_id>
Get all cards in a board, by board ID.

Expected response code: 200 OK

Expected response: Array of Card JSON objects. For example, 
```
[
    {
        "card_id": 3,
        "likes_count": 0,
        "message": "This is a test card."
    },
    {
        "card_id": 6,
        "likes_count": 2,
        "message": "This is another test card."
    },
    {
        "card_id": 5,
        "likes_count": 1,
        "message": "This is a third test card"
    }
]
```
If no cards present in the board, returns an empty array. 

Error responses:

|Error|Response JSON|Meaning|
|---|---|---|
|400 Bad Request| {"msg": "Invalid Board ID <board_id>."}| The board ID provided in the request is an invalid format. Int required.|
|404 Not Found| {"msg": "Board ID <board_id> does not exist." | The board ID provided in the request is not present in the database. |
   

## PATCH /cards/<card_id>/like

## DELETE /cards/<card_id>




