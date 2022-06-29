## POST /cards
Create a new card.

Expected request body JSON: {"message": string, "board_id": int}

Expected response: {"New card #<card_id> successfully created"}, Status 201

Error responses:

|Error|Response JSON|Meaning|
|---|---|---|
|400 Bad Request| {"msg": "Invalid data: Missing <missing element>"}|The request body is invalid; a required element is missing. Check request body includes board_id, message|
|400 Bad Request| {"msg": "Invalid Board ID '<board_id>'."}| The board ID provided in the request is an invalid format|
   


## GET /cards/board/<board_id>

## PATCH /cards/<card_id>/like

## DELETE /cards/<card_id>




