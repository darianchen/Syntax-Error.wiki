```javascript
{entities {
  users: {
      1: {
        id: 1,
        username: "Prashanth Chandrasekar",
        email: "prashanthchandrasekar@example.com",
        bio: "Hello World!",
        reputation: 100                 
      },
      2: {
        id: 2,
        username: "Alan Turing",
        email: "alanturing@example.com",
        bio: "Computer science rocks!",
        reputation: 200                     
      },
      3: {
        id: 3,
        username: "John von Neumann",
        email: "johnvonneumann@example.com,
        bio: "I am a genius!",
        reputation: 700       
      }
   },
   questions: {
       1:{ 
         id: 1,
         views: 1000,
         author_id: 1,
         tag_ids: [1],
         comment_ids: 1,
         vote_ids: 1,
         title: "How do you print something to the console on JavaScript?",
         body: "I have been stuck on this for over an hour!"
       },
       2: { 
         id: 2,
         views: 1000,
         author_id: 2,
         tagIds: [1, 2],
         comment_ids: 2,
         vote_ids: 2,
         title: "Why is React so hard?",
         body: "I can't understand it at all!"
       }
   },
   answers: {
       10: {
         id: 11,      
         answerer_id: 2,
         question_id: 1,
         comment_ids: [5],
         vote_ids: [3],
         body: "You just have to use console.log() dummy!"      
       },
       20: {
         id: 12,      
         answerer_id: 3,
         question_id: 2,
         comment_ids: [6],
         vote_ids: [4],
         body: "Cuz you aren't trying hard enough!"  
       }
   },
   tags: {
       1: {
         id: 1,
	 name: "JavaScript"      
       },
       2: {
         id: 2,      
         name: "React"
       }
   },
   taggings: {
       1: {
         id: 1,
         tag_id: 1,
         question_id: 1
       }
   },
   badges: {
       1: {
         id: 1,
	 name: "Nice Question"
	 description: "Question score of 10 or more"      
       }
   },
   user_badges: {
       1: {
         id: 1,
         badge_id: 1,
         user_id: 1
       }
   },
   ui: {
     loading: true/false,
     modal: true/false
   },
   session: { 
     currentUserId: 1, 
   },
   errors: {
     login: ["Incorrect username/password combination"]
   }
}
```