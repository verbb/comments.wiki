### Comment ElementType

The Comment ElementType provides the following properties, which can be called when using the provided template tags.


**Properties**

- `id` - ID of the comment.
- `elementId` - ID of the element this comment was made on.
- `elementType` - Name of the element this comment was made on (Entry, Asset, etc).
- `userId` - ID of the user who made this comment (null if anonymous comment).
- `parentId` - ID of comment responding to. Only applicable when replying to another comment.
- `status` - The status of this comment. Options of `approved`, `pending`, `spam`, `trashed`.
- `name` - Name of the commenter. Anonymous users only.
- `email` - Email address of the commenter. Anonymous users only.
- `url` - The URL that this comment was made from.
- `ipAddress` - Commenters IP Address.
- `userAgent` - Commenters User Agent.
- `comment` - The comment text.
- `isClosed` - Comments can be closed for an element, allowing existing comments to be visible, but no new comments to be made. Editing, deleting and replying are disabled. This may also return true if you've set a value for 'Auto-close comments' in the plugin settings.
- `flags` - A collection of [flags](https://github.com/engram-design/Comments/wiki/Comment-ElementType#flags) for this comment.
- `isFlagged` - If a comment receives more than a certain amount of flags, `isFlagged` will be true. This limit is configurable through the plugin settings. 
- `votes` - A collection of [votes](https://github.com/engram-design/Comments/wiki/Comment-ElementType#votes) for this comment.
- `voteCount` - The total number of votes for this comment. Takes into account downvotes and upvotes.
- `canVote` - Returns true if the user can vote on this comment. Must be a registered user and cannot be their own comment.
- `canUpVote` - Checks `canVote` first, then checks to see if this user has already upvoted.
- `canDownVote` - Checks `canVote` first, then checks to see if this user has already downvoted.
- `isPoorlyRated` - If a comment receives more than a certain amount of downvotes, `isPoorlyRated` will be true. This limit is configurable through the plugin settings. 


**Actions**

- `deleteActionUrl` - The url action end-point to delete (trash) a comment. This can be called directly, or via Ajax.
- `flagActionUrl` - The url action end-point to record a flag on a comment. This can be called directly, or via Ajax.
- `upvoteActionUrl` - The url action end-point to upvote a comment. This can be called directly, or via Ajax.
- `downvoteActionUrl` - The url action end-point to downvote a comment. This can be called directly, or via Ajax.


### Flags

Users can flag a comment as inappropriate. Note that only logged in users should be able to flag a comment.

**Properties**

- `id` - ID of the flag.
- `commentId` - ID of the comment this flag was made on.
- `userId` - The user ID of the user who made this flag.

### Votes

Users can vote on a comment, which they may agree, or disagree with. Note that only logged in users should be able to vote on a comment.

**Properties**

- `id` - ID of the vote.
- `commentId` - ID of the comment this vote was made on.
- `userId` - The user ID of the user who made this vote.
- `upvote` - If this vote was recorded as an upvote.
- `downvote` - If this vote was recorded as an downvote.