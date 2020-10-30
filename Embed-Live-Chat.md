## Zammad Chat

### Embed a chat
Use the `zammad_register_chat` function either within `init`or `admin_init` hook to add a chat.

```
add_action('init', function () {
        if (function_exists('zammad_register_chat')) {
            zammad_register_chat($chatId, $args);
        }
    });
```

This is very flexible as you can register different chat topics e.g. based on a users state (logged in/out, member/visitor,...) or any other WordPress conditions.
Only set the `$chatId` to the topic you have previously set up in Zammad. You can override the chat options individually by using the second `$args` parameter (see next section for available options).
So a Dashboard integration could look like this:

```
add_action('admin_init', function () {
    if (function_exists('zammad_register_chat')) {
        // Logged in user at least with editor role, load chat with topic '2'
        if (is_user_logged_in() && current_user_can('edit_posts')) {
            zammad_register_chat( 2, [
                'buttonClass' => 'button action',
                'target' => '$("#wpbody")'
            ] );
        }
    }
});
```

### Change option defaults
You can change the default options of Zammad Chat via `zammad_wp:chat:defaults` filter.

```
add_filter('zammad_wp:chat:defaults', function ($defaults) {
    return wp_parse_args(
        [
            'debug' => true,
            'title' => __('Talk to us!', 'text-domain')
        ],
        $defaults
    );
});
```

The available options are:

| Options                    | Default                            | Type            | Description                                                                                                                                                                                                              |
| -------------------------- | ---------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| chatId                     | `1`                                | `Number`        | Default identifier of the chat-topic.                                                                                                                                                                                    |
| background                 | `#0073aa`                          | `HEX`           | Default background color.                                                                                                                                                                                                |
| show                       | `true`                             | `Boolean`       | Show the chat when ready.                                                                                                                                                                                                |
| target                     | `$('body')`                        | `jQuery Object` | Where to append the chat to.                                                                                                                                                                                             |
| host                       | `(Empty)`                          | `String`        | If left empty, the host gets auto-detected. The auto-detection reads out the host from the <script> tag. If you don't include it via a <script> tag you need to specify the host.                                        |
| debug                      | `false`                            | `Boolean`       | Enables console logging.                                                                                                                                                                                                 |
| chatTitle                  | `'<strong>Chat</strong> with us!'` | `String`        | Welcome Title shown on the closed chat. Can contain HTML.                                                                                                                                                                |
| fontSize                   | `undefined`                        | `String`        | CSS font-size with a unit like 12px, 1.5em. If left to undefined it inherits the font-size of the website.                                                                                                               |
| flat                       | `false`                            | `Boolean`       | Removes the shadows for a flat look.                                                                                                                                                                                     |
| buttonClass                | `'open-zammad-chat'`               | `String`        | Add this class to a button on your page that should open the chat.                                                                                                                                                       |
| inactiveClass              | `'is-inactive'`                    | `String`        | This class gets added to the button on initialization and gets removed once the chat connection got established.                                                                                                         |
| cssAutoload                | `true`                             | `Boolean`       | Automatically loads the chat.css file. If you want to use your own css, just set it to false.                                                                                                                            |
| cssUrl                     | `undefined`                        | `String`        | Location of an external chat.css file.                                                                                                                                                                                   |
| formFallback               | `false`                            | `Boolean`       | Fallback to form, see next section for description                                                                                                                                                                       |
| formFallbackHTML           | Zammad Default Form HTML           | `String`        | Allows overwriting Zammad default fallback form. See chapter "HTML Forms integration" for more details.                                                                                                                  |
| formFallbackMessage        | See includes/function/chat.php     | `String`        | Message displayed above the Fallback Form, if no agent is available                                                                                                                                                      |
| loaderWaitingMessage       | See includes/function/chat.php     | `String`        | Message in chat modal, when waiting for agent to answer                                                                                                                                                                  |
| waitingListWaitingMessage  | See includes/function/chat.php     | `String`        | Message in chat modal, if user already waits a bit longer                                                                                                                                                                |
| waitingListTimeoutMessage  | See includes/function/chat.php     | `String`        | Message displayed above the Fallback Form, if user waited too long                                                                                                                                                       |


### Embed a chat with form fallback
The Zammad team states a bad user experience if "a chat window will appear on the website, but no one is online. Just a “Leave a message” form shows up."
This is why such a functionality is not embedded in Zammad. if no agent is available to talk to, the chat is hidden.
However, as a client stated: "We need to give the impression that we are there, ready to support. You know what I mean."
So against the recommendation of Zammad we introduced a workaround to load the Zammad form within the chat modal, if no agent is available.

```
add_action('init', function () {
    zammad_register_chat( 1, [
        'formFallback' => true
    ] );
});
```