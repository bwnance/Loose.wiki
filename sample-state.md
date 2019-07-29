```{ 
    "entities": {
      "users": {
        1: {
          id: 1,
          username: "bwnance",
          messages: [10,11],
          user_channel_ids: [],
          mod_channel_ids: [1,2]
        },
        2: {
          id: 2,
          username: "alvin",
          messages: [20,21,22],
          permission_ids: [3,4],
          user_channel_ids: [1],
          mod_channel_ids: [2],
         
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
        },
        101: {
          id: 101,
          channel_id: 3,
          sender_id: 1,
          body: "Hey Alvin, this is a PM!"
        },
        201: {
          id: 101,
          channel_id: 3,
          sender_id: 2,
          body: "Wow Brandon, great job!"
        },
      },
      "channels": {
        1: {
          id: 1,
          title: "general",
          member_ids: [1,2]
        },
        2: {
          id: 2,
          title: "feedback",
          member_ids: [1,2]
        }
      },
      "dms": {
      1: {
        id: 1,
        title: "alvin_brandon", // for internal use only -- DM title will be determined client-side
                               // channel title is all the users of a DM minus the current user.
        member_ids: [1,2],
      }
      }
    }
   }