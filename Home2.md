Business Rules:

BER Rule ID                | Rule Description                          | Classic Rule ID | MVP Mapping |
--------------------------:|-------------------------------------------|:---------------:|:-----------:|
BER_RULE_ORDER_TOKEN_1     |The token order status can be one of the following: <br\> • O – token offer has been set <br\> • L – token offer has lapsed, or user wants to activate it later <br\> • A – token pending authorisation (applies only to tokens paid for from multi-auth accounts) <br\> • P – order in progress (fully authorised) <br\> • D – order complete, token in transit <br\> • E – token activated for use <br\> Note: If a token has not yet been ordered, the token order status is “O” or “L” | 6.7.1.1       | NA          |
BER_RULE_ORDER_TOKEN_2     | If the token order status is not set (null), the token settings menu option should not be visible and the user cannot order a token | 6.7.1.2 | N/A |
