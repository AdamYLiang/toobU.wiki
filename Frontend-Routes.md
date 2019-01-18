## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `VideoIndex`
    + `VideoIndexItem`

+ `/login`
  + `SessionForm`

+ `/signup`
  + `SessionForm`

+ `/videos/:videoId`
  + `VideoComponent`
  + `CommentIndex`
    + `CommentIndexItem`

+ `/videos/new`
  + `VideoForm`

+ `/videos/:videoId/edit`
  + `VideoForm`

+ `/users/:userId`
  + `UserComponent`
  + `ChannelIndex`
    + `ChannelIndexItem`

+ `/users/:userId/edit`
  + `UserForm`

+ `/channels/:channelId`
  + `ChannelComponent`
  + `VideoIndex`
    + `VideoIndexItem`
