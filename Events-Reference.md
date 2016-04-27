## Events Reference

To learn more about how events work, see the [Craft documentation on events](http://buildwithcraft.com/docs/plugins/hooks-and-events#events).

#### onBeforeSaveComment
Raised before a comment is saved. Event handlers can prevent the comment from getting saved by setting `$event->performAction` to false.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that is about to be saved.

```
craft()->on('comments.onBeforeSaveComment', function($event) {
    $comment = $event->params['comment'];
    $event->performAction = false;
});
```

#### onSaveComment
Raised after a comment has been saved.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that has been saved.

```
craft()->on('comments.onSaveComment', function($event) {
    $comment = $event->params['comment'];
});
```

#### onBeforeDeleteComment
Raised before a comment is 'deleted' - set to trashed in reality. Event handlers can prevent the comment from getting deleted by setting `$event->performAction` to false.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that is about to be deleted.

```
craft()->on('comments.onBeforeDeleteComment', function($event) {
    $comment = $event->params['comment'];
    $event->performAction = false;
});
```

#### onDeleteComment
Raised after a comment has been 'deleted' - set to trashed in reality.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that has been deleted.

```
craft()->on('comments.onDeleteComment', function($event) {
    $comment = $event->params['comment'];
});
```

#### onBeforeFlagComment
Raised before a comment is flagged. Event handlers can prevent the comment from getting flagged by setting `$event->performAction` to false.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that is about to be flagged.

```
craft()->on('comments.onBeforeFlagComment', function($event) {
    $comment = $event->params['comment'];
    $event->performAction = false;
});
```

#### onFlagComment
Raised after a comment has been flagged.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that has been flagged.

```
craft()->on('comments.onFlagComment', function($event) {
    $comment = $event->params['comment'];
});
```

#### onBeforeVoteComment
Raised before a comment is voted on. Event handlers can prevent the comment from getting voted on by setting `$event->performAction` to false.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that is about to be voted on.

```
craft()->on('comments.onBeforeVoteComment', function($event) {
    $comment = $event->params['comment'];
    $event->performAction = false;
});
```

#### onVoteComment
Raised after a comment has been voted on.

Params:
- comment – The [CommentModel](https://github.com/engram-design/Comments/wiki/Comment-Model) that has been voted on.

```
craft()->on('comments.onVoteComment', function($event) {
    $comment = $event->params['comment'];
});
```