Welcome to the API-Project Wiki!

I have had a lot of difficulties with this project, I've been deferred a lot on this project and it has taught me a lot
For one I vastly underestimated the workload of this project and therefore didn't dedicate enough time to complete it the first time around.

I had a lot of difficulties getting all the relationships setup and conceptualized in my head to be able to write the routes that I needed and when they 
were buggy it was very hard to debug them because I was not sure what was really happening if the source of the bug was my database setup, relationships, my requests, datatype errors, server errors, or even some spelling errors(table/model/migration naming most of the time were the culprit)

Once I was able to mostly set up my routes the other main issue plaguing me was not setting up a testing environment, I was adding everything and pushing everything on the MAIN branch and testing on render by manually inputting the URL and using fetch requests to somewhat test some.

After setting up the postman environments and organizing my routes, it become MUCH easier to keep track of my progress and what was and what was not working at the time


One of the main problems that were not due to poor organizational skills/planning was interpreting the relationships between the tables in my database and how they interacted with each other when dealing with routes that utilized them. For example, membership routes were confusing due to how connected they were to a lot of the other tables, and making sure my routes were pulling the correct information took being able to recognize data flow correctly which took me a bit to fully map out. Simple parts of my code were failing simply due to incorrect dataflow assumptions that I had, and were fixed swiftly when I spent the time to make sure they were set up correctly.

Further database optimization was done in my seed data in order to more accurately test edge cases and invalid requests later on which helped me pinpoint where the routes were failing, and eventually, everything was working perfectly!