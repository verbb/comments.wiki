### Vote Model

Users can vote on a comment, which they may agree, or disagree with. Note that only logged in users should be able to vote on a comment.

### Attributes

#### id
ID of the vote.

#### comment
The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) this vote was made on.

#### user
The [UserModel](https://craftcms.com/docs/templating/usermodel) for the user who made this vote.

#### upvote
If this vote was recorded as an upvote.

#### downvote
If this vote was recorded as an downvote.