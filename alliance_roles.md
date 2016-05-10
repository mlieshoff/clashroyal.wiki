# ~/assets/csv_logic/alliance_roles.csv
| No. | "Name" | "Level" | "TID" | "CanInvite" | "CanSendMail" | "CanChangeAllianceSettings" | "CanAcceptJoinRequest" | "CanKick" | "CanBePromotedToLeader" | "CanPromoteToOwnLevel" | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| 1 | "String" | "int" | "String" | "Boolean" | "Boolean" | "Boolean" | "Boolean" | "Boolean" | "Boolean" | "Boolean" | 
| 2 | "NonMember" | 0 |   | "false" | "false" | "false" | "false" |   |   |   | 
| 3 | "Member" | 1 | "TID_ALLIANCE_ROLE_MEMBER" | "false" | "false" | "false" | "false" | "false" |   |   | 
| 4 | "Leader" | 20 | "TID_ALLIANCE_ROLE_LEADER" | "true" | "true" | "true" | "true" | "true" | "true" |   | 
| 5 | "Elder" | 5 | "TID_ALLIANCE_ROLE_ELDER" | "true" | "false" | "false" | "true" | "true" |   |   | 
| 6 | "Co-leader" | 10 | "TID_ALLIANCE_ROLE_CO_LEADER" | "true" | "true" | "true" | "true" | "true" | "true" | "true" | 
