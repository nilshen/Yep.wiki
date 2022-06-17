* {
*   entities: {
*     comments: {
*       1: {
*         id: 1,
*         body: "taste good, portion is good",
*         authorId: 11,
*       },
*       2: {
*         id: 2,
*         body: "taste bad, portion is small too",
*         authorId: 25,
*       },
*     },
*     users: {
*       11: {
*         id: 11,
*         username: "nycfoodie",       
*       },
*       25: {
*         id: 25,
*         username: "exploreNYC",
*       }
*     },
*     likes: {
*         1: {
*            id: 1, 
*            userId: 2,
*            commentId: 1
*         }
*     }
*   },
*   ui: {
*     loading: true/false,
*     modal: true/false
*   },
*   errors: {
*     login: ["Incorrect username/password combination"],
*     chirpForm: ["Comment body cannot be blank"],
*   },
*   session: { currentUserId: 25 }
* }