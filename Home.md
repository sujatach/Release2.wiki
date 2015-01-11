Business Rules:

BER Rule ID                   | Rule Description                          | Classic Rule ID | MVP Mapping |
-----------------------------:|-------------------------------------------|:---------------:|:-----------:|
BER_RULE_ACTIVATE_TOKEN_1     | If the token order status is not set (null), the token settings menu option should not be visible and the user cannot order a token | 6.7.1.2 | N/A |
BER_RULE_ACTIVATE_TOKEN_2     | If a token order is in progress (token order status is “A”, “P” or “D”), the token status page displays the appropriate status      | 6.7.1.5 | N/A |