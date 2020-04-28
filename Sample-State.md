```javascript
{
    entities: {
                    users: {
                                3: {
                                        id: 3,
                                        username: 'bluebird34',
                                        email: 'bluebird34@blue.com,
                                        videos: [1, 5, 10]
                                },
                                4: {
                                        id: 4,
                                        username: 'hairbrush92',
                                        email: 'hairbrush92@whereismyhairbrush.com',
                                        videos: [3, 8]
                                    },
                                11: {
                                        id: 11,
                                        username: 'animaldude2',
                                        email: 'amazinganimals@zoosrus.com',
                                        videos: [2]
                                    }
                            },
                  comments: {
                                2: {
                                        id: 2,
                                        body: 'Who wants to go to the zoo?',
                                        upvoteCount: 113,
                                        downvoteCount: 4,
                                        parentId: nil,
                                        videoId: 2,
                                        authorId: 3,
                                    },
                                11: {
                                        id: 11,
                                        body: 'Not me',
                                        upvoteCount: 11,
                                        downvoteCount: 122,
                                        parentId: 2,
                                        videoId: 2,
                                        authorId: 4,
                                    }
                            },
                    videos: {
                                2: {
                                        id: 2,
                                        title: 'Lions in the wild',
                                        description: 'Cool video of Lions hunting Gazelle in the wild',
                                        viewCount: 2841,
                                        videoUrl: 'siteUrlTBD',
                                        likeCount: 213,
                                        dislikeCount: 13,
                                        userId: 11,
                                    }
                            },
                     likes: {
                                8: {
                                        id: 8,
                                        videoId: 2,
                                        likerId: 3,
                                        positiveLike: true
                                    },
                                14: {
                                        id: 14,
                                        videoId: 2,
                                        likerId: 4,
                                        positiveLike: false
                                    }
                            }
                     votes: {
                                2: {
                                        id: 2,
                                        commentId: 2,
                                        voterId: 11,
                                        positiveVote: true
                                    }
                            }

              }
      errors: {
                    VideoPage: ["Video does not exist"]
                    SignIn: ["Wrong username and password combination]
              }
}
```