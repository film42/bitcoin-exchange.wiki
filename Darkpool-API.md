# Orders

## Place Order

POST /orders

Request


    {
        "quantity": "<number>",
        "price": "<number>",
        "side": "[buy|sell]",
        "type": "[market|limit|stop]",
        "threashold": "<number>?"
    }

Response


    {
        "id": "<UUID>"
    }


## Cancel Order
DELETE /orders/\<order-id\>

It should return a 200 or 204 if the order is canceled.

It should return a 409 or something if the order could not be canceled.

## Get Order
GET /orders/\<order-id\>

Response

    {
        "quantity": "<number>",
        "current_quantity": "<number>",
        "price": "<number>",
        "side": "[buy|sell]",
        "type": "[market|limit|stop]",
        "threashold": "<number>?",
        "status": "<status>", // What are the legal values of "status"?
        "settled": "<boolean>",
        "create_at": "<time>",
        "fulfilled_at": "<time>
    }