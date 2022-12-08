![image](https://user-images.githubusercontent.com/100194132/206323676-ee2e57d3-b687-4719-a066-53aa005e621b.png)

Table Questions {
*   id int pk
*   userid int
*   title string(150)
*   question string
*   tried_expected string
*   tags string
*   created_at datetime
*   updated_at datetime

}

Table Users {
*   id int pk
*   Email string
*   password string
*   bio string
*   location string
*   full_name string(150)
*   title string(50)
*   created_at datetime
*   updated_at datetime

}

Table Answers {
*   id int pk
*   questionid int
*   userid int
*   body string
*   created_at datetime
*   updated_at datetime

}

Table Likes {
*   id int pk
*   questionid int
*   userid int

}

Table upvotes {
*   id int pk
*   answerid int
*   userid int

}

Table downvotes {
*   id int pk
*   answerid int
*   userid int

}



* Ref: "Users"."id" < "Questions"."userid"

* Ref: "Questions"."id" < "Answers"."questionid"

* Ref: "Users"."id" < "Answers"."userid"

* Ref: "Users"."id" <> "upvotes"."userid"

* Ref: "Users"."id" <> "downvotes"."userid"

* Ref: "Answers"."id" < "upvotes"."answerid"

* Ref: "Answers"."id" < "downvotes"."answerid"

* Ref: "Questions"."id" < "Likes"."questionid"

* Ref: "Users"."id" < "Likes"."userid"