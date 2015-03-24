### Comment ElementType

The Comment ElementType provides the following properties, which can be called when using the provided template tags.


### Properties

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


### Flags

Users can flag a comment as inappropriate, you can use the following properties on the Comment element.

- `flagActionUrl` - The url action end-point to record a flag on a comment. This can be called directly, or via Ajax.
- `isFlagged` - If a comment receives more than a certain amount of flags, `isFlagged` will be true. This limit is configurable through the plugin settings.
- `flagCount` - The total amount of flags reported on this comment.


### Votes

Users can vote on a comment, which they may agree, or disagree with.

- `upvoteActionUrl` - The url action end-point to upvote a comment. This can be called directly, or via Ajax.
- `downvoteActionUrl` - The url action end-point to downvote a comment. This can be called directly, or via Ajax.
- `voteCount` - The total amount of votes reported on this comment.
