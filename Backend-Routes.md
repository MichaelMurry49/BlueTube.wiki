## users
  - GET /api/users/:user_id - Displays user profile page
  - POST /api/users - Sign up

## session
  - POST /api/session - log in
  - DELETE /api/session - log out

## videos
  - GET /api/video/:user_id - Fetch video
  - GET /api/results/:search - Fetch videos matching a specific filter
  - POST /api/users/:user_id/videos - Upload video
  - DELETE /api/users/:username/videos/:video_id - Remove video
  - PATCH /api/users/:username/videos/:video_id - edit video

## comments
  - POST /api/videos/:video_id/comments - Post comment
  - DELETE /api/videos/:video_id/comments - Delete comment

## likes
  - POST /api/videos/:video_id/likes - Like/dislike a video
  - DELETE /api/videos/:video_id/likes - Remove like/dislike

## votes
 - POST /api/comments/:comment_id/upvotes - Upvote/downvote a comment
 - DELETE /api/comments/:comment_id/upvotes - Remove upvote/downvote

