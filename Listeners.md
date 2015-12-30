## Example

```HTML+erb
<span <%= listener_attrs(@user, :friend_count) %>> <%= @user.friend_count %> </span>
```

## Options

### reveal_hide
If this option is set to `true`, The DOM element will toggle between hidden and shown based on the value of the broadcast attribute. A javascript falsy value, the string `'false'`, or the string `'hide'` will cause the element to be hidden, other values will cause it to be revealed.

```HTML+erb
<%= link_to 'Publish', publish_article_path(article),
      data: listener_hash(@article, :publishable, reveal_hide: true) %>
```

In the example above, we want to reveal or hide the link to publish an article based on real-time changes in the publishability of the article. If the article is :publishable, then the link will be revealed. If :publishable has one of the values listed above, the article will be hidden. Presumably such changes occur due to AJAX requests from other parts of the page, or even possibly from actions of other users collaborating on the article in real time.
