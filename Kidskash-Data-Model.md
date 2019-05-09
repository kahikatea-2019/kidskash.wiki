### This is a guide - if you feel changes are needed please talk to other team member.  
### Details of seed information below.


***

### Parents table

id | username | password |
---|----------|----------|
1  | Jane     | #        | 
2  | John     | #        | 

### Children table

id |child_name| display_URL |parents_id|
---|----------|-------------|----------|
1  | Joni     | image       | 1        |
2  | Jenny    | image       | 2        |

### Tasks table

id | content       | stars |parents_id|
---|---------------|-------|----------|
1  | wash dishes   |  3    | 1        |
2  | finish reading|  4    | 1        |

### Wishes table

id | content       | stars |parents_id|children_id |
---|---------------|-------|----------|------------|
1  | lollipop      |  ?    | 1        | 1          |
2  | new toy       |  ?    | 1        | 1          |

### Journal table

id | content                | parents_id |
---|------------------------|------------|
1  | nice job               | 1          | 
2  | not finish the task    | 1          | 

