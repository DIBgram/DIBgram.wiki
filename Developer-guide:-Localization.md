UI elements in both DIBgram and Telegram Desktop are localized, so code should not contain plain English text.

Instead, you need to use language pack strings.

## Knowing which language pack string to use

A good place to look for the right string is the built-in English language pack, located in [`src/dibgram/language-pack/english.json`](https://github.com/DIBgram/DIBgram/blob/main/src/dibgram/language-pack/english.json).

Use the find feature of your browser / text editor (<kbd>Ctrl</kbd>+<kbd>F</kbd>) to search for the string.

![Searching for a string](https://user-images.githubusercontent.com/67197540/142725079-0df22f63-7e02-46ea-9403-69e726e9f1db.png)

The strings are in the format of key:value pairs. In this example, the key is `lng_context_restrict_user`.

## Using a language pack string

To use the language pack string in your code, you need to import the `__` function from [`src/dibgram/language-pack/language-pack.js`](https://github.com/DIBgram/DIBgram/blob/main/src/dibgram/language-pack/language-pack.js).

```js
import __ from '../../language-pack/language-pack';
```
Note: The number of times `../` is used may vary, depending on how deep the file is in project folder.

Then call the function with the language pack string:

```jsx
<Menu.MenuContents>
    <Menu.MenuItem onClick={()=> { /* code to restrict user */ }}>
        {__('lng_context_restrict_user')}
    </Menu.MenuItem>
</Menu.MenuContents>
```

### Formatting parameters

Some language pack strings contain {formatting_parameters}. 
```json
"lng_user_action_choose_sticker": "{user} is choosing a sticker",
```

To fill them out, you need to call `__fmt`.

**Import:**
```js
import __, {__fmt} from '../../language-pack/language-pack';
```

**Use:**
```jsx
<span className="chat-action">
    {__fmt('lng_user_action_choose_sticker', {
        user: users[update.user_id],
    }}
</span>
```

### Pluralized strings

If you see several similar strings, each with a key having the character `#` and a `{count}` formatting parameter, it is a pluralized string. 
```json
"lng_unread_bar#one": "{count} Unread Message",
"lng_unread_bar#other": "{count} Unread Messages",
```

To use a pluralized string, you need to use `__pl`.

**Import:**

```js
import __, {__pl} from '../../language-pack/language-pack';
```

**Use:**
```jsx
<div className="unread">
    {__pl('lng_unread_bar', chat.unread_count)}
</div>
```

Some pluralized strings have other formatting parameters too.
```json
"lng_action_game_you_scored#one": "You scored {count} in {game}",
"lng_action_game_you_scored#other": "You scored {count} in {game}",
```

Usage is similar to `__pl`:
```jsx
<ServiceMessage>
    {__pl('lng_action_game_you_scored', message.content.score, {
        game: game.content.title
    }
</ServiceMessage>
```

## When the text does not appear on Telegram Desktop

In some cases, the text you want to place in the UI does not appear in Telegram desktop.
An example is the about dialog, which includes content which does not apply to DIBgram.

The solution is: **DIBgram-specific strings** (also called 'special strings')

> **Note: Only use DIBgram-specific strings when there it is the only available solution.**

### Introducing a new string

Adding a DIBgram-specific string requires you to do so in [our Crowdin project.](https://crowdin.com/project/dibgram/content/strings).
But there is bad news: You do not have the permission to do this.

Instead, you can write in your pull request that a new DIBgram-specific string is added. If the pull request is accepted, the administrator will add the string to Crowdin.

### Using a string in the app

There are modified versions of `__`, `__fmt` and `__pl` for DIBgram-specific strings. 
They are called `_s__`, `_s__fmt` and `_s_pl`.

> **Note: Unlike `__`, `_s__` is a named export.**

**Example:**
```jsx
<ToolStrip.ToggleButton 
    text={_s__('lngd_settings_advanced_rtl')} 
    {/* ... */}
/>
```

> **DIBgram-specific strings should have keys starting with `lngd_`. (This is not a technical requirement, but rather a standard)**
