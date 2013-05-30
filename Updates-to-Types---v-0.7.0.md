#### Deprecated Types and their Equivalents
|**Deprecated Types**             |**Equivalents Types**            |
|:-------------------------------:|:-------------------------------:|
|AmountDetails                    |Details                          |
|Link                             |Links                            |
|SubTransaction                   |RelatedResources                 |
|Resource                         |(Removed)                        |
|                                 |CreditCardHistory(Newly Added)   |
|                                 |HyperSchema(Newly Added)         |
|                                 |Transactions(Newly Added)        |

#### Attributes added/removed/changed from Types
|**Types**                        |**Attributes**                            |**Equivalent**                                           |
|:-------------------------------:|:----------------------------------------:|:-------------------------------------------------------:|
|Address                          |type                              |(Removed)                                                |
|Capture                          |authorizationId                   |(Removed)                                                |
|                                 |description                       |(Removed)                                                |
|CreditCardToken                  |                                          |last4 (Newly Added)                              |
|                                 |                                          |type (Newly Added)                               |
|Refund                           |update_time                      |(Removed)                                                |
|                                 |description                      |(Removed)                                                |
|Transaction                      |                            |transactions (Newly Added)          |
