# Orders

## Place Order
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
Order is canceled by id.

## Get Order
Get order by id.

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