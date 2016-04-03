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

* Nested aggregation with group-by

SELECT DISTINCT G.gName FROM Game G, Review R, HasGenre H WHERE gName LIKE '%' AND G.currentPrice >20 AND (SELECT AVG(rating) FROM Game G2, Review R2 WHERE G2.gameID = R2.gameReviewedID AND G2.gName = G.gName) >3 GROUP BY G.gName DESC

* Delete operation

DELETE FROM Account 
WHERE userName = 'jimmy'

* Update operation

UPDATE Account a 
SET a.description = 'random description' 
WHERE a.username = 'jimmy' 

**List all functional dependencies that are applicable to the table (including the ones involving the primary key). For each functional dependency, briefly describe its meaning in English.**


**Account:**

userID -> userName, password, description (Primary Key)

**FriendsWith:**

No FD's (all attr's are part of primary key)

**FriendGroup:**

gID -> groupName, groupDesc, creatorUserID, dateCreated (Primary Key)

**WithinGroup:**

No FD's (all attr's are part of primary key)

**Player:**

No FD's (all attr's are part of primary key)

**Developer:**

No FD's (all attr's are part of primary key)

**Admin:**

No FD's (all attr's are part of primary key)

**Game**

gameID -> gName, gDescription, creatorID, currentPrice (Primary Key)

**Review**

reviewID -> reviewDesc, rating, datePosted, reviewerID, gameReviewedID (Primary key)

**Genre**

No FD's (all attr's are part of primary key)

**OwnsGame**

ownerID, gameID -> playHours, priceBoughtAt (Primary Key)

**HasGenre**

No FD's (all attr's are part of primary key)

**Achievement**

aID -> aDesc, aName, totalNeeded, gameID (Primary Key)

**HasWorkTowards**

playerID, aID -> progress, isComplete (Primary Key)

progress, aID -> isComplete (isComplete is a function of progress and totalNeeded which is static for each achievement)

**InAchievement**

No FD's (all attr's are part of primary key)


