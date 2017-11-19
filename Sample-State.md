```javascript
{
   entities: {
      users: {
         1: {
            id: 1,
            username: "Sansa_Stark"
         }
      },
      boards: {
         1: {
            id: 1
            name: "House Stark Ambitions"
            user_id: 1,
            starred: false,
            lists: [ 13, 14 ]
            contributors: [ 7, 18, 22]
         }
      },
      lists: {
         13: {
            id: 13
            title: "Personal Vendettas"
            board_id: 1,
            cards: [ 33, 34]
         14: {
            id: 13
            title: "Family Goals"
            board_id: 1,
            cards: [ 64, 65]
         }
      },
       cards: {
         33: {
           id: 33,
           title: "New Hubby",
           description: "I'm better off alone but what can ya do =/",
           due_date: null,
           list_id: 13,
           comments: [54, 68]
         },
         34: {
           id: 34,
           title: "Revenge!",
           description: "He's had it coming for a while now...",
           due_date: null,
           list_id: 13,
           comments: [72, 86]
         }
      },
      comments: {
         54: {
           id: 1,
           body: "Whoever I choose, they better enjoy snow!",
           card_id: 33,
           author_id: 1
         },
         68: {
           id: 2,
           body: "Marriage for love is overrated.",
           card_id: 33,
           author_id: 7
         }
      }
   },
   ui: {
      loading: true/false
   },
   errors: {
      login: ["Invalid username or password"],
      signup: ["Password must be at least 6 characters"]
   },
   session: {
      currentUser: {
         id: 1,
         username: "Sansa_Stark",
         img_url: "https://static.pizzabottle.com/wp-content/uploads/2017/07/sansastark.png"
      }
   }
}

               

             