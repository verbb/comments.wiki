
## Single-line comment form

With this template tag, you can output a list of comments for the particular entry, along with a form for your users to fill out to comment. It also includes an individual form for each comment, to allow direct response to another users comment.

```
{% set params = {
	order: 'dateCreated asc',
} %}

{{ craft.comments.form(entry, params) }}
```

### Parameters

- `entry` _(EntryModel)_ - Pass in the EntryModel to fetch comments for. Required.
- `params` _(object)_ - Options to filter comments by. Supports any options available to [http://buildwithcraft.com/docs/templating/craft.entries](craft.entries). Optional

The template tag does not include any CSS or JS to assist with your forms. The HTML code is based largely on Bootstrap, and is easily stylable through the many classes provided. Have a look at [comments.html](https://github.com/engram-design/Comments/master/comments/templates/_forms/templates/comment.html) for the templating code used.

To customise this form, consult the [Overriding templates](https://github.com/engram-design/Comments/wiki/Template-Reference#overriding-templates) section.


## Get all comments

This tag allows you to fetch all comments, according to the criteria you provide. This is useful for retrieving all comments for user (for use in their account), and lots more.

```
{% set params = {
	userId: currentUser.id,
	limit: 10,
	status: 'pending'
} %}

{{ craft.comments.all(params) }}
```

### Parameters

- `params` _(object)_ - Options to filter comments by. Available options are any attribute of the [Comment](https://github.com/engram-design/Comments/wiki/Comment-ElementType) Element Type.


## Overriding templates

If you'd prefer to make your own templates for listing comments - go right ahead! You can either use the `all` tag to completely write your own, or override the default templates for the single-line `form` tag.

To override the `form` tag templates, first create a folder in your templates folder. Go to the Comments plugin settings, and enter this folder name in the field provided, and hit Save.

Navigate to the following file in the plugin directory `craft/plugins/comments/templates/_forms/templates/comment.html`. Copy this file into the folder your created in your templates folder. You're now all set to change anything you like in this file.

You'll have access to the following variables globally in the template:

```
{
	entry, // the EntryModel that we're fetching comment on
	comments, // a structured, nested array of all comments for this entry
}
```

You'll notice that there are 2 macros defined in the `comments` template - `commentForm()` and `printComments()`. They are recursive, to make threaded commenting possible. You're free to implement this however you like, but please read the [Comment form](https://github.com/engram-design/Comments/wiki/Template-Reference#comment-form) section to ensure your form contains all the required fields.


## Comment form

You can create your own commenting form, should you wish. There are some required fields and settings that you must include however. Below is the simplest form implementation:

```
<form method="post">
    <input type="hidden" name="action" value="comments/add">
    <input type="hidden" name="entryId" value="{{ entry.id }}">
    {% if currentUser %}<input type="hidden" name="userId" value="{{ currentUser.id }}">{% endif %}
    {{ getCsrfInput() }}

    {% if not currentUser %}
        <input name="fields[name]" type="text" />

        <input name="fields[email]" type="text" />
    {% endif %}

    <input name="fields[comment]" type="text" />

    <input type="submit" value="Add Comment" />
</form>
```

The crucial parts are the `name` attributes for form elements, along with the `entryId` and `action` hidden fields. If you do not wish to support anonymous comments, remove the `userId` hidden input, and the fields inside the `if not currentUser` conditional.


## Full example

To get you started, we've provided a fully styled, Ajax-ready template to assist in getting things going. Have a look at our [example.html](https://github.com/engram-design/Comments/master/examples/example.html) file for more information.
