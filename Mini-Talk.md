**LIVE PREVIEW (Pre-2021):** [Cinderellaesque](https://watatomo.github.io/tl/post/the_spectacular_cinderella_show/mini_talk/tomoya/2/)  
**LIVE PREVIEW (2021~):** [Who Am I?](https://watatomo.github.io/tl/post/sanctuary/mini_talk/wataru/2/)

# Usage
You *must* place this Javascript file before `<!-- more -->`.
```html
<script src="https://cdn.jsdelivr.net/gh/enstars/tl-utils@1.2.4/merged.min.js"></script>
```

# Syntax
Using [Hexo Bubble](https://github.com/enstars/hexo-bubble)...

**Pre-2021**
```html
<div class="minitalk" character="Character">
    <div class="minitalk-option">
        <div class="minitalk-option_header">
            Option 1
        </div>
        <div class="minitalk-option_content ">
            <ul class="tabber">
                <li class="active"><a data-tab="1a-n">Normal</a></li>
                <li><a data-tab="1a-r">Rare</a></li>
            </ul>
            <div data-tab="1a-n">
                {% bubble Character %}
                    Text
                {% endbubble %}
            </div>
            <div data-tab="1a-r" style="display: none">
                {% bubble Character %}
                    Text
                {% endbubble %}
            </div>
        </div>
    </div>
    <div class="minitalk-option">
        <div class="minitalk-option_header">
            Option 2
        </div>
        <div class="minitalk-option_content ">
            <ul class="tabber">
                <li class="active"><a data-tab="1b-n">Normal</a></li>
                <li><a data-tab="1b-r">Rare</a></li>
            </ul>
            <div data-tab="1b-n">
                {% bubble Character %}
                    Text
                {% endbubble %}
            </div>
            <div data-tab="1b-r" style="display: none">
                {% bubble Character %}
                    Text
                {% endbubble %}
            </div>
        </div>
    </div>
</div>
```

**2021~**
```html
<div class="minitalk" character="Character">
    <div class="minitalk-option">
        <div class="minitalk-option_header">
            Option 1
        </div>
        <div class="minitalk-option_content">
            {% bubble Character %}
                text
            {% endbubble %}
        </div>
    </div>
    <div class="minitalk-option">
        <div class="minitalk-option_header">
            Option 2
        </div>
        <div class="minitalk-option_content">
            {% bubble Character %}
                Text
            {% endbubble %}
        </div>
    </div>
    <div class="minitalk-option">
        <div class="minitalk-option_header">
            Option 3
        </div>
        <div class="minitalk-option_content">
            {% bubble Character %}
                Text
            {% endbubble %}
        </div>
    </div>
</div>