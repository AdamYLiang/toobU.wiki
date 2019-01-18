# Sample State

```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "An Amazing Video",
        description: "Truly Fantastic",
        url: "https://www.youtube.com/watch?FILLERTEXT",
        channel_id: 1,
        commentIds: [1],
        numLikes: 3,
        numDislikes: 0
      },
      2: {
        id: 2,
        title: "A Terrible Video",
        description: "Truly subpar",
        url: "https://www.youtube.com/watch?TEXTFILLER",
        channel_id: 1,
        commentIds: [2]
        numLikes: 0,
        numDislikes: 3
      },
      3: {
        id: 3,
        title: "Some random songs",
        description: "Listen while you work",
        url: "https://www.youtube.com/watch?v=dgCnYsDTiXU",
        channel_id: 2
      },
    },
    users: {
      17: {
        id: 11,
        username: "video_enjoyer_17",
        likedCommentIds: 2,
        likedVideoIds: [1, 3],
        subscribedChannelIds: [2]
        
      },
      18: {
        id: 25,
        username: "HughMann",
      }
    },
    channels: {
      1: {
        id: 1,
        name: "I Enjoy Videos",
        description: "I enjoy watching nice videos",
        user_id: 17,
        video_ids: [1,2]
        numSubscribers: 1 
      },
      2: {
        id: 2,
        name: "Ordinary",
        description: "Brilliant",
        user_id: 18,
        video_ids: [3],
        numSubscriber: 1
      },
    }
    comments: {
      1: {
        id: 1,
        body: "This is an amazing video",
        user_id: 17,
        numLikes: 0,
        numDislikes: 0,
        video_id: 1
      },
      2: {
        id: 2,
        body: "This is a terrible video",
        user_id: 18,
        numLikes: 1,
        numDislikes: 0,
        video_id: 2
      },
    }
    playlists: {
      1: {
        id: 1,
        title: "Random Playlist",
        author_id: 17,
        video_ids: [1,3]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment cannot be blank"],
  },
  session: { currentUserId: 17 }
}
```