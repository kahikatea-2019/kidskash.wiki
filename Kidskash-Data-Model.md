### This is a guide - if you feel changes are needed please talk to other team member.  
### Details of seed information below.


***

### Parents table

id | username | hash |
---|----------|----------|
1  | Jane     | #        | 
2  | John     | #        | 

### Children table

id |child_name| display_URL |parents_id|
---|----------|-------------|----------|
1  | Amy      | image       | 1        |
2  | BamBam   | image       | 2        |
2  | Dani     | image       | 2        |
2  | Ete      | image       | 2        |
2  | Philip   | image       | 2        |

### Tasks table

id | content       | stars |parents_id|
---|---------------|-------|----------|
1  | wash dishes   |  3    | 1        |
2  | finish reading|  4    | 1        |

### Starbank table

id | children_id   | stars |
---|---------------|-------|
1  | 1             |  50   |
2  | 2             |  50   |
3  | 3             |  50   |
4  | 4             |  50   |
5  | 5             |  50   |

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

