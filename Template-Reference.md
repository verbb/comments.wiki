
## Single-line comment form

With this template tag, you can output a list of comments on a particular element, along with a form for your users to fill out to comment. It also includes an individual form for each comment, to allow direct response to another users comment.

```
{% set params = {
	order: 'dateCreated asc',
} %}

{{ craft.comments.form(entry.id, params) }}
```

### Parameters

- `element.id` _(int)_ - The ID of the element to fetch comments on. Required.
- `params` _(object)_ - Options to filter comments by. Supports any options available to [craft.entries](http://buildwithcraft.com/docs/templating/craft.entries). Optional

The template tag does not include any CSS or JS to assist with your forms. The HTML code is based largely on Bootstrap, and is easily stylable through the many classes provided. Have a look at [comments.html](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates) for the templating code used.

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

If you'd prefer to make your own templates for listing comments - go right ahead! You can either use the `all()` tag to completely write your own, or override the default templates for the single-line `form()` tag.

To override the `form()` tag templates, first create a folder in your templates folder. Go to the Comments plugin settings, and enter this folder name in the field provided, and hit Save.

Navigate to the following folder in the plugin directory `craft/plugins/comments/templates/_forms/templates`. Copy all the files in this folder into the folder your created in your templates folder. You're now all set to change anything you like in this file.


### Template files

There are a number of template files that are available to you. You can use all, just the `comments.html` file, or create your own. The only compulsory file is the `comments.html` file.


#### comments.html [view template](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/comments.html)

This is the main template called by the `form()` tag - this is a required template. It simply calls the two templates below. You could contain all your templates through this single template file - that's entirely up to you.

You'll have access to the following variables globally in the template:

```
{
	element, // the ElementModel that we're fetching comment on
	comments, // a structured, nested array of all [Comments](https://github.com/engram-design/Comments/wiki/Comment-ElementType) for this element
}
```


#### comment.html [view template](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/comment.html)

This contains a macro that recursively prints out a list of comments for the current element. This produces a tree-like list of comments.

It also includes a comment form underneath each comment, to allow users to easily reply to a comment.

Separate files are used to print out the body of the comment, depending on the status of the comment (see [comments-approved.html](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/comments-approved.html), [comments-spam.html](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/comments-spam.html), [comments-pending.html](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/comments-pending.html), [comments-trashed.html](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/comments-trashed.html) ).

#### form.html [view template](https://github.com/engram-design/Comments/blob/master/comments/templates/_forms/templates/form.html)

A simple form that handles both logged-in users, and anonymous users. There are some required fields and settings that you must include however. Below is the simplest form implementation with all required fields:

```
<form method="post" action="" accept-charset="UTF-8">
    <input type="hidden" name="action" value="comments/add">
    <input type="hidden" name="elementId" value="{{ element.id }}">
    {{ craft.comments.protect() }}
    {{ getCsrfInput() }}

    {% if not currentUser %}
        <input name="fields[name]" type="text" />

        <input name="fields[email]" type="text" />
    {% endif %}

    <textarea name="fields[comment]"></textarea>

    <input type="submit" value="Add Comment" />
</form>
```

The crucial parts are the `name` attributes for form elements, along with the `elementId` and `action` hidden fields. If you do not wish to support anonymous comments, remove the fields inside the `if not currentUser` conditional.

The `craft.comments.protect()` call includes additional fields that are used to prevent spam comments being submitted. Read the [Anti-Spam](https://github.com/engram-design/Comments/wiki/Anti-Spam) page for more.


## Full example

To get you started, we've provided a fully styled, Ajax-ready template to assist in getting things going. Have a look at our [example.html](https://github.com/engram-design/Comments/blob/master/examples/example.html) file for more information.