### Installing

Install the plugin as you would any other:
- Add the comments directory into your craft/plugins directory.
- Navigate to Settings -> Plugins and click the "Install" button.
- Navigate to the Comments section in your main Control Panel Navigation

Once done, continue on to look at the [Comments Control Panel](https://github.com/engram-design/Comments/wiki/Control-Panel#comments-control-panel), or dive straight into [templating](https://github.com/engram-design/Comments/wiki/Template-Reference) to actually use commenting on your site.

### Comments Control Panel

Comments are managed through a dedicated page in your Control Panel. You'll find it's very similar to editing entries or categories in Craft.

<img src="https://raw.githubusercontent.com/engram-design/Comments/master/screenshots/main.png" />

The left-hand sidebar groups all comments by the element they were made on.

You can filter the right-hand side table as you need to. It's especially useful to filter by a comments status. You can also use the checkboxes on each row to update multiple comment's status at once.


### Editing a comment

Clicking on the first column will take you to the a page where you can edit a comment. Here you can view all information regarding the comment, such as date, URL, IP Address, User Agent and more.

You are able to change a comment's text and status from this page.

<img src="https://raw.githubusercontent.com/engram-design/Comments/master/screenshots/edit.png" />


### Where's the delete?

You may have noticed that you cannot currently delete a comment. This is due to the fact that if users have commented on a comment you have deleted - it will break these comments. 

Instead, comments that wish to be deleted should have their status changed to 'Trashed'. This will prevent the comment from being shown in your comment list, instead showing '[Comment Deleted]' where the original comment text would be.

Commenters who have commented on this 'trashed' comment will still be visible.
