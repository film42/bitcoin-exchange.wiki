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
        "originalQuantity": "<number>",
        "currentQuantity": "<number>",
        "price": "<number>",
        "side": "[buy|sell]",
        "type": "[market|limit|stop]",
        "threashold": "<number>?",
        "status": "<status>", // What are the legal values of "status"?
        "settled": "<boolean>",
        "create_time": "<time>", // Do we want this?
        "finish_time": "<time> // Do we want this?
    }