### Comment ElementType

The Comment ElementType provides the following properties, which can be called when using the provided template tags.


### Properties

- `id` - ID of the comment.
- `entryId` - ID of the entry this comment was made on.
- `userId` - ID of the user who made this comment (null if anonymous comment).
- `parentId` - ID of comment responding to. Only applicable when replying to another comment.
- `status` - The status of this comment. Options of `approved`, `pending`, `spam`, `trashed`.
- `name` - Name of the commenter. Anonymous users only.
- `email` - Email address of the commenter. Anonymous users only.
- `url` - The URL that this comment was made from.
- `ipAddress` - Commenters IP Address.
- `userAgent` - Commenters User Agent.
- `comment` - The comment text.
