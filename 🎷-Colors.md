### Basic color classes

```css
.bg { background-color: lavender }

.bg-black { background-color: black; }
.bg-white { background-color: white; }

.clr-black { color: black; }
.clr-white { color: white; }

.button, .count-card, .box {
    background-color: lavender; 
}

.pre { background-color: whitesmoke; }
```

![light](https://raw.githubusercontent.com/siznax/moo-img/main/moo%20light.png)

See [moo/Moo/play/static/style.css](https://github.com/siznax/moo/blob/main/Moo/play/static/style.css)

### Custom color

Reserved color classes (used throughout ``moo`` templates)

* ``.bg-*`` element ``background-color:`` classes
* ``.clr-*`` font ``color:`` classes

Besides, the basic colors above, default browser fonts and colors are
used unless you add style to:
[moo/Moo/play/static/custom.css](https://github.com/siznax/moo/blob/main/Moo/play/static/custom.css)

### Custom color example

Custom basic colors

```css
/*
  Native values from Safari audio element (dark to light)
 
    1: rgb(36,36,36)    <= background
    2: rgb(76,76,76)    <= slider-right
    3: rgb(135,135,135) <= slider-left
    4: rgb(156,156,156) <= time remaining
    5: rgb(227,227,227) <= play button
*/

.bg-1 { background-color: rgb(36,36,36);    }
.bg-2 { background-color: rgb(76,76,76);    }
.bg-3 { background-color: rgb(135,135,135); }
.bg-4 { background-color: rgb(156,156,156); }
.bg-5 { background-color: rgb(227,227,227); }

.clr-1 { color: rgb(36,36,36);    }
.clr-2 { color: rgb(76,76,76);    }
.clr-3 { color: rgb(135,135,135); }
.clr-4 { color: rgb(156,156,156); }
.clr-5 { color: rgb(227,227,227); }
```

Custom highlight colors

```css
/*
  Highlight colors (shades of pink, "dark" to light)
 
    a: rgb(255,96,178)
    b: rgb(255,75,161)
    c: rgb(254,168,252)
*/

.bg-a { background-color: rgb(255,96,178); }
.bg-b { background-color: rgb(255,75,161); }
.bg-c { background-color: rgb(254,168,252); }

.clr-a { color: rgb(255,96,178); }
.clr-b { color: rgb(255,75,161); }
.clr-c { color: rgb(254,168,252); }
```

![custom-dark](https://raw.githubusercontent.com/siznax/moo-img/main/moo%20dark.png)

See [moo/Moo/play/static/custom-dark.css](https://github.com/siznax/moo/blob/main/Moo/play/static/custom-dark.css)
