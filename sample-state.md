```{ 
    "entities": {
      "users": {
        1: {
          id: 1,
          username: "bwnance",
          messages: [10,11],
          channel_permissions: {
            1: "ADMIN",
            2: "ADMIN"
          }
        },
        2: {
          id: 2,
          username: "alvin",
          messages: [20,21,22],
          permission_ids: [3,4]
          channel_permissions: {
            1: "USER",
            2: "MOD"
          }
        }
      },
      "messages": {
        10: {
          id: 10,
          channel_id: 1,
          sender_id: 1,
          body: "Hello World!"
        },
        11: {
          id: 11,
          channel_id: 2,
          sender_id: 1,
          body: "What a great app!"
        },
        20: {
          id: 20,
          channel_id: 2,
          sender_id: 1,
          body: "Wow!"
        },
        21: {
          id: 21,
          channel_id: 2,
          sender_id: 2,
          parent_message_id: 11,
          body: "I know, right?!"
        },
        22: {
          id: 22,
          channel_id: 1,
          sender_id: 2,
          body: "Hellooooo World!"
        }
      },
      "channels": {
        1: {
          id: 1,
          title: "general"
        },
        2: {
          id: 2,
          title: "feedback",
        }
      }
    }
   }