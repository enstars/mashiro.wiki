**LIVE PREVIEW:** [TL archive](https://watatomo.github.io/tl/post/hexo-bubble/)

# Syntax
```html
<div character="Character" attribute>
    <p>TEXT</p>
    <p><b>BOLD TEXT</b></p>
</div>
```

Or using [Hexo Bubble](https://github.com/enstars/hexo-bubble)...

```markdown
{% bubble [Character] [attribute] %}
    You can use *Markdown* in the text.

    Create a new bubble by leaving an empty line between text.
{% endbubble %}
```

# Options
`Character` must be capitalized. All 49 EnStars characters and Anzu have styles, but you can place any name in there. ([Stylesheet](https://github.com/enstars/tl-utils/blob/main/bubble/enst.css))

Available attributes
- `unknown`: Blacks out the icon and uses a gray background
- `hidden`: Blacks out the icon but leaves a colored background

Custom elements (If using [Hexo Bubble](https://github.com/enstars/hexo-bubble))
- `<thought></thought>`, `<th></th>`: To wrap around thoughts. It's in a blue color.
- `<hold></hold>`, `<ho></ho>`: Prevents special characters being cut-off by word wrap.

# Customization
Make your own variables by following the format below.

```css
[character="Name"][attribute] {
    --color: #Hex;
    --light-mode: hsl(Hue, 54%, 93%);
    --dark-mode: hsl(Hue, 12%, 25%);
    --icon: url("URL");
}
[character="Name"]::before {
    content: 'Name';
}
```