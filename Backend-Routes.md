## users
  - `GET` `/api/users/:user_id` - Displays user profile page
  - `POST` `/api/users` - Sign up

## session
  - `POST` `/api/session` - log in
  - `DELETE` `/api/session` - log out

## videos
  - `GET` `/api/video/:user_id` - Fetch video
  - `GET` `/api/results/:search` - Fetch videos matching a specific filter
  - `POST` `/api/videos` - Upload video
  - `DELETE` `/api/videos/:video_id` - Remove video
  - `PATCH` `/api/videos/:video_id` - edit video

## comments
  - `POST` `/api/videos/:video_id/comments` - Post comment
  - `DELETE` `/api/comments/:comment_id` - Delete comment

## likes
  - `POST` `/api/videos/:video_id/likes` - Like/dislike a video
  - `DELETE` `/api/likes/:like_id` - Remove like/dislike
  - `PATCH' `/api/likes/:like_id` - Edit like status (positive negative)

## votes
 - `POST` `/api/comments/:comment_id/votes` - Upvote/downvote a comment
 - `DELETE` `/api/votes/:vote_id` - Remove upvote/downvote
 - `PATCH`- `/api/votes/:vote_id` - Edit vote status status (positive negative)

