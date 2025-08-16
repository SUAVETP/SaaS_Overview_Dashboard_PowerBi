\### accounts.csv

| Column         | Type       | Description                                |

|----------------|------------|--------------------------------------------|

| account\_id     | ID         | Unique customer (primary key)              |

| account\_name   | string     | Fictional company name                     |

| industry       | categorical| SaaS vertical (e.g., DevTools, EdTech)     |

| country        | string     | ISO-2 country code                         |

| signup\_date    | date       | Account creation date                      |

| referral\_source| categorical| organic, ads, event, partner, other        |

| plan\_tier      | categorical| Initial plan (Basic, Pro, Enterprise)      |

| seats          | integer    | Licensed user count                        |

| is\_trial       | boolean    | Currently trialing                         |

| churn\_flag     | boolean    | Churned at any point                       |



\### subscriptions.csv

| Column           | Type       | Description                            |

|------------------|------------|----------------------------------------|

| subscription\_id  | ID         | Unique subscription (primary key)      |

| account\_id       | ID (FK)    | Links to accounts.account\_id           |

| start\_date       | date       | Subscription start                     |

| end\_date         | date       | Nullable for active plans              |

| plan\_tier        | categorical| Plan at time of billing                |

| seats            | integer    | Licensed seats                         |

| mrr\_amount       | currency   | Monthly revenue                        |

| arr\_amount       | currency   | Annual revenue                         |

| is\_trial         | boolean    | Trial status                           |

| upgrade\_flag     | boolean    | Plan upgraded mid-cycle                |

| downgrade\_flag   | boolean    | Plan downgraded mid-cycle              |

| churn\_flag       | boolean    | True if ended                          |

| billing\_frequency| categorical| monthly or annual                      |

| auto\_renew\_flag  | boolean    | 80% true                               |



\### feature\_usage.csv

| Column           | Type       | Description                            |

|------------------|------------|----------------------------------------|

| usage\_id         | ID         | Unique usage event                     |

| subscription\_id  | ID (FK)    | Links to subscriptions.subscription\_id |

| usage\_date       | date       | Date of usage                          |

| feature\_name     | categorical| From pool of 40 SaaS features          |

| usage\_count      | integer    | Event frequency                        |

| usage\_duration\_secs | integer | Time spent                             |

| error\_count      | integer    | Logged errors                          |

| is\_beta\_feature  | boolean    | 10% flagged as beta                    |



\### support\_tickets.csv

| Column                  | Type       | Description                          |

|-------------------------|------------|--------------------------------------|

| ticket\_id               | ID         | Unique ticket                        |

| account\_id              | ID (FK)    | Links to accounts.account\_id         |

| submitted\_at            | datetime   | Time opened                          |

| closed\_at               | datetime   | Time resolved                        |

| resolution\_time\_hours   | float      | Duration                             |

| priority                | categorical| low, medium, high, urgent            |

| first\_response\_time\_minutes | integer| Minutes to first response            |

| satisfaction\_score      | integer    | 1–5 (null = no response)             |

| escalation\_flag         | boolean    | True if escalated                    |



\### churn\_events.csv

| Column              | Type       | Description                           |

|---------------------|------------|---------------------------------------|

| churn\_event\_id      | ID         | Unique churn instance                 |

| account\_id          | ID (FK)    | Links to accounts.account\_id          |

| churn\_date          | date       | When account left                     |

| reason\_code         | categorical| pricing, support, features, etc.      |

| refund\_amount\_usd   | currency   | $0 default, 25% have credit/refund    |

| preceding\_upgrade\_flag| boolean | Had upgrade within 90 days             |

| preceding\_downgrade\_flag| boolean| Had downgrade within 90 days          |

| is\_reactivation     | boolean    | 10% were previously churned           |

| feedback\_text       | string     | Optional customer comment             |



---
