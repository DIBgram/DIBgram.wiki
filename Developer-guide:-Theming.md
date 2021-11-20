## Theming

As you know, DIBgram and Telegram Desktop support themes. (DIBgram does not support _custom_ themes yet)

To achieve theming, the CSS colors in the app need to change depending on the selected theme. The best solution for this is to use **CSS variables.**

As a result, you should not directly write the CSS color yourself, because it will remain fixed regardless of the theme. Instead, you need to use CSS variables:
```scss
// Bad:
color: #ffffff;

// Good:
color: var(--theme-color-windowFg);
```

As you see, the format is `var(--theme-color-themeColorName)`. Note that the CSS variable name uses kebab-case but the theme color name itself is camelCase.

Some more examples:

```scss
background-color: var(--theme-color-windowShadowBg);
background-color: var(--theme-color-activeButtonBg);
color: var(--theme-color-windowFg);
color: var(--theme-color-windowSubTextFg);
fill: var(--theme-color-menuIconFg);
```

To get the theme color name, you need to use the theme editor of Telegram Desktop.  
To open it, go to _settings -> chat settings -> ... -> Create new theme -> CREATE_. A theme editor will open to the right.  
Use the search tool to find the right theme color. You can also change the color to see if it is the correct one.
