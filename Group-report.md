**A short description of what the project accomplished**
Our app is a game library app with three main user types: Player, Developer, and Admin. Developer can create/edit/delete games and add/edit/delete achievements of their own games. Players can add/delete games made by developers. Players can also write a review and rate games out of 10. Players and developers can add/delete each others to/from their own friend list. They can also create a group and other users can also join or leave group. Only creator of group is allowed to edit/delete group. Admin can delete anything that they deem necessary.  
 
**A description of how your final schema differed from the schema you turned in. If the final schema differed, why? Note that turning in a final schema that's different from what you planned is fine, we just want to know what changed and why.**

For the most part our schemas before we started implementation were pretty spot on. We were just missing one or two foreign key constraints overall and added one additional check constraint to the Account table. The foreign key was needed because the Achievement table had no connection with Game. The check constraint was later added to fit the marking criteria, this was not very crucial in our implementation as we were simply checking the condition with Java instead.

**A list of the SQL queries used**
* Selection query

SELECT A.userID 
FROM Account A 
WHERE A.userName='tom'

* Join query

SELECT R.reviewID, A.userName, G.gName 
FROM Review R 
INNER JOIN Account A on A.userID=R.reviewerID 
INNER JOIN Game G on G.gameID=gameReviewedID

* Division query

SELECT * 
FROM Account A 
WHERE A.userID !=1 AND A.userName LIKE "%" AND NOT EXISTS (SELECT * 
                                                           FROM Player P 
                                                           WHERE A.userID=P.playerID)
* Aggregation query

SELECT COUNT(*) As numplayers 
FROM HasWorkTowards H
WHERE H.aID=" + aID + " AND H.isComplete=true

SELECT DISTINCT G.gName 
FROM Game G, Review R, HasGenre H 
WHERE gName LIKE '%' AND G.gameID = H.gameID AND H.genre='Adventure' AND G.currentPrice >60 AND 
   (SELECT avg(rating) 
    FROM Game G2, Review R2 
    WHERE G2.gameID = R2.gameReviewedID AND G2.gName = G.gName) >=1

* Nested aggregation with group-by

* Delete operation

DELETE FROM Account 
WHERE userName = 'jimmy'

* Update operation

UPDATE Account a 
SET a.description = 'random description' 
WHERE a.username = 'jimmy' 

**List all functional dependencies that are applicable to the table (including the ones involving the primary key). For each functional dependency, briefly describe its meaning in English.**

