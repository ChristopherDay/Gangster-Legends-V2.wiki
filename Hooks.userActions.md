**userAction**
This hook is run when ever a user does something

```php
new Hook("userAction", function () {
  debug($action);
});
```

| Module               | Desc                                               | User                | ID                                    | Success    | Reward               |
| -------------------- | -------------------------------------------------- | ------------------- | ------------------------------------- | ---------- | -------------------- |
| **rank**             | The user has just ranked up                        | The user ID         | 0                                     | true       | New Rank ID          |
| **bullets**          | The user has just brought some bullets             | The user ID         | 1                                     | true       | Qty Brought          |
| **bank.sendMoney**   | The user has sent some money                       | The senders user ID | User ID of receiver                   | true       | Money Sent           |
| **bank.withdraw**    | The user has just withdrew money                   | The user ID         | 0                                     | true       | Money Withdrawn      |
| **bank.deposit**     | The user has just deposited money                  | The user ID         | 0                                     | true       | Money Deposited      |
| **crimes**           | The user has just commited a crime                 | The user ID         | Crime ID                              | true/false | Money Earned         |
| **chase**            | The usr has just tried to escape from the police   | The user ID         | 0                                     | true/false | Money Earned         |
| **logout**           | The user has just logged out                       | The user ID         | The user ID                           | true       | 0                    |
| **bounties.remove**  | The user has just removed a bounty                 | The user ID         | User ID of the bountied user          | true       | Cost to remove       |
| **bounties.add**     | The user has just removed a bounty                 | The user ID         | User ID of the bountied user          | true       | Cost to add          |
| **blackmarket**      | The user has just brought a new item               | The user ID         | Item ID                               | true       | 0                    |
| **kill**             | The user has just shot someone                     | The User ID         | User ID of the victim                 | true/false | Bullets Shot         |
| **jail**             | The user just tried to break someone out of jail   | The user ID         | User ID of the inmate                 | true/false | 0                    |
| **detectives**       | The user has just hired some detectives            | The user ID         | The user id of the victim             | true       | Cost to hire         |
| **property.drop**    | The user has just dropped a property               | The user ID         | Location of property                  | true       | The type of property |
| **propety.transfer** | The user has just transfered a property            | The user ID         | The user ID who received the property | true       | The type of property |
| **garage.sell**      | The user has just sold a car                       | The user ID         | Car ID                                | true       | Value of car         |
| **garage.crush**     | The user has just crushed a car                    | The user ID         | Car ID                                | true       | Bullets earned       |
| **garage.repair**    | The user has just repaired a car                   | The user ID         | Car ID                                | true       | Cost to repair       |
| **theft**            | The user has just tried to steal a car             | The user ID         | Stolen Car ID                         | true/false | Value of car         |
| **travel**           | The user has just traveled to a different location | The user ID         | Location ID                           | true       | 0                    |
| **login**            | The user has just logged in                        | The user ID         | The user ID                           | true       | 0                    |

