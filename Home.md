# Development
Currently md_popups is under development, but I want to lay out the current plan/roadmap for it.  This is open to discussion if anyone is interested.  Discussion should be conducted either [here](https://github.com/facelessuser/sublime-markdown-popups/issues/1) or [here](http://www.sublimetext.com/forum/viewtopic.php?f=5&t=21467).

# CSS theme
I currently have not choosen to pull colors from color schemes as don't believe they will be easy to translate to a markdown theme.  Some themes use background colors to style certain things, some foreground.  Maybe in a markdown theme, you want to style the background vs the foreground etc.  Instead I have opted for a css theme for now.

I would possibly consider reading colors from themes in the future, but it would be more that the theme would provide specific entries for md_popups to read; md_popups would not scan the file and try to figure out what was what.  Entries would be standardized and predictable.

Though css can be appended via API calls, it is recommended to stick to color classes in the default theme as your on the fly color may clash with the current theme.  Appending formatting is fine.

## Theme Specs
Themes will provide general markdown formatting and styling for the markdown.  Markdown code will be wrapped in a div with class `content`.

```css
/* General Markdown */
html { background-color: #393b3d; } /* Html fake border color */
/* Defines the general look of the font and provides a little margin. */
body {
    color: #CCCCCC;
    background-color: #232628;
    margin: 1px;
    font-size: 1em;
}
/* Headers */
h1, h2, h3, h4, h5 { color: #99cc99; }
h1 { font-size: 1.5em; }
h2, h3, h4, h5 { font-size: 1.2em; }
/* Blockquote support. */
blockquote {
    padding: 0.5em;
    display: block;
    color: #888888;
    font-style: italic;
}
/* Horizontal rule support */
hr {
    display: block;
    padding: 1px;
    margin: 1em 3em;
    background-color: #393b3d;
}
/* Description list support */
dl {
    display: block;
    margin-top: 1em;
    margin-bottom: 1em;
    margin-left: 0;
    margin-right: 0;
}
dt { display: block; font-style: italic; font-weight: bold; }
dd { display: block; margin-left: 2em; }
a { color: #6699cc; } /* Links */
.content { margin: 0.5em; } /* Content wrapper div. */
/* Admonition blocks */
.admonition { padding: 0.5em; background-color: #293138; }
.hint, .tip { padding: 0.5em; background-color: #2E3633; }
.danger, .error { padding: 0.5em; background-color: #372D30; }
.important, .attention { padding: 0.5em; background-color: #293638; }
.caution, .warning { padding: 0.5em; background-color: #37302C; }
.note { padding: 0.5em; background-color: #38362E; }
```

To allow plugin developers to use colors that correspond with a like theme, md_popups will expect some standardized classes to be in the CSS.  These classes are very generic and not meant to be exact scopes in a theme, but are meant to generally give the impression of the theme as some themes don't color certain scopes and color other scopes different than other themes.  It is unreasonable to provide every possible scope allowed in a Sublime color scheme file, popups aren't meant to be code windows with their own syntax lexers.

```css
/* General classes that give the feel of a theme. */
.st-background { background-color: #232628 }
.st-foreground { color: #CCCCCC; }
.st-comment { color: #888888; }
.st-constant {color: #F99157;}
.st-keyword { color: #CC99CC; }
.st-string { color: #99CC99; }
.st-entity { color: #6699CC; }
.st-storage { color: #FFCC66; }
.st-variable { color: #66CCCC; }
.st-invalid { color: #F2777A; }
```

As themes will often wildly differ in colors for scopes, it can be kind of unpredictable when trying to pick a scope that matches a feeling or tone.  So themes will also provide colors to convey a feeling or tone.  Currently it is limited.  As time goes on, others may be added:

```css
/*
Colored emphasis to convey a feeling when
we don't want to gamble with what color the st-classes will return.
 */
.neutral { color: #3e999f; }
.positive { color: #66CCCC; }
.negative { color: #F2777A; }
.mark-neutral { background-color: #3e999f; color: #fafdff; }
.mark-positive { background-color: #66CCCC; color: #fafdff; }
.mark-negative { background-color: #F2777A; color: #fafdff; }
```

Lastly, a pygments theme can be provided for code highlighting.  A couple of tweaks must be made to satisfy the weak CSS engine used in Sublime tooltips.  Traditionally pygments theme will include a class for the parent div and then classes for the individual child spans.  The CSS engine in Sublime doesn't handle `.parent_class .child_class`, so parent classes are stripped. We do try and individual style the overall fenced code blocks and inline code blocks to ensure background and foreground colors come out as expected.  Fenced blocks are classed with `codehilite` and inline blocks are styled with `inlinehilite`.

```css
/* Code Highlighting */
.codehilite { padding: 0.5em; }
.codehilite, .inlinehilite { background-color: #282b2d; color: #cccccc }
.c { color: #888888; font-style: italic } /* Comment */
.err { color: #F2777A } /* Error */
.k { color: #CC99CC; font-weight: bold } /* Keyword */
.l { color: #F99157 } /* Literal */
.n { color: #cccccc } /* Name */
.o { color: #66CCCC } /* Operator */
.p { color: #cccccc } /* Punctuation */
.cm { color: #888888; font-style: italic } /* Comment.Multiline */
.cp { color: #888888; font-weight: bold } /* Comment.Preproc */
.c1 { color: #888888; font-style: italic } /* Comment.Single */
.cs { color: #888888; font-style: italic } /* Comment.Special */
.gd { color: #F2777A } /* Generic.Deleted */
.ge { font-style: italic } /* Generic.Emph */
.gh { color: #cccccc; font-weight: bold } /* Generic.Heading */
.gi { color: #99CC99 } /* Generic.Inserted */
.gp { color: #888888; font-weight: bold } /* Generic.Prompt */
.gs { font-weight: bold } /* Generic.Strong */
.gu { color: #66CCCC; font-weight: bold } /* Generic.Subheading */
.kc { color: #CC99CC; font-weight: bold } /* Keyword.Constant */
.kd { color: #CC99CC; font-weight: bold } /* Keyword.Declaration */
.kn { color: #CC99CC; font-weight: bold } /* Keyword.Namespace */
.kp { color: #CC99CC; font-weight: bold } /* Keyword.Pseudo */
.kr { color: #CC99CC; font-weight: bold } /* Keyword.Reserved */
.kt { color: #FFCC66; font-weight: bold } /* Keyword.Type */
.ld { color: #99CC99 } /* Literal.Date */
.m { color: #F99157 } /* Literal.Number */
.s { color: #99CC99 } /* Literal.String */
.na { color: #6699CC } /* Name.Attribute */
.nb { color: #6699CC } /* Name.Builtin */
.nc { color: #F2777A; font-weight: bold } /* Name.Class */
.no { color: #F2777A } /* Name.Constant */
.nd { color: #66CCCC } /* Name.Decorator */
.ni { color: #cccccc } /* Name.Entity */
.ne { color: #F2777A; font-weight: bold } /* Name.Exception */
.nf { color: #6699CC; font-weight: bold } /* Name.Function */
.nl { color: #cccccc } /* Name.Label */
.nn { color: #cccccc } /* Name.Namespace */
.nx { color: #6699CC } /* Name.Other */
.py { color: #cccccc } /* Name.Property */
.nt { color: #F2777A } /* Name.Tag */
.nv { color: #F2777A } /* Name.Variable */
.ow { color: #66CCCC } /* Operator.Word */
.w { color: #cccccc } /* Text.Whitespace */
.mb { color: #F99157 } /* Literal.Number.Bin */
.mf { color: #F99157 } /* Literal.Number.Float */
.mh { color: #F99157 } /* Literal.Number.Hex */
.mi { color: #F99157 } /* Literal.Number.Integer */
.mo { color: #F99157 } /* Literal.Number.Oct */
.sb { color: #99CC99 } /* Literal.String.Backtick */
.sc { color: #cccccc } /* Literal.String.Char */
.sd { color: #888888 } /* Literal.String.Doc */
.s2 { color: #99CC99 } /* Literal.String.Double */
.se { color: #F99157 } /* Literal.String.Escape */
.sh { color: #99CC99 } /* Literal.String.Heredoc */
.si { color: #F99157 } /* Literal.String.Interpol */
.sx { color: #99CC99 } /* Literal.String.Other */
.sr { color: #99CC99 } /* Literal.String.Regex */
.s1 { color: #99CC99 } /* Literal.String.Single */
.ss { color: #99CC99 } /* Literal.String.Symbol */
.bp { color: #F99157 } /* Name.Builtin.Pseudo */
.vc { color: #F2777A } /* Name.Variable.Class */
.vg { color: #F2777A } /* Name.Variable.Global */
.vi { color: #F2777A } /* Name.Variable.Instance */
.il { color: #F99157 } /* Literal.Number.Integer.Long */
```

# Plans

- [x] Markdown parsing can be bypassed via the API call if a call needs to use straight HTML and for whatever reason the HTML doesn't pass well through the Markdown parser.

- [x] Support and style as much HTML as reasonable; things like tables Sublime doesn't support.  Sublime already supports p, br, a, b, u, i, a, h1..h6, big, tt, div, ul, ol, img.
    - [x] General styling for already supported tags if needed.
    - [x] style to work correctly hr.
    - [x] style blockquotes to work correctly.
    - [x] As pre and code isn't really supported, come up with a way to format markdown code to look as if it does.
    - [x] style dl, dt, dd to work correctly.
    - [x] Look into possibly other tags and markdown support

- [x] Cache CSS for up to X stylesheets and for T amount of time
- [x] Cache brightness detection for schemes for X stylesheets and for T amount of time

- [x] Global settings in User/Preference.sublime-settings
    - [x] Control caching
    - [x] Allow mapping color scheme X to tooltip theme Y. Should allow mapping of multiple.
    - [x] Allow a user to override default dark and light tooltip theme.
    - [x] Global disable
    - [x] Debug

- [x] Loading CSS themes
    - [x] If a plugin directly provides CSS via the API call, it will be used instead of loading any others.
    - [x] Plugins can append additional CSS via the API call.
    - [x] Themes will be first check for mappings and apply a theme mapping if available.
    - [x] If mapping css load fails, it will fallback to default color detection of current theme and apply the appropriate dark or light theme.
    - [x] If no mapping is defined, it will detect brightness of theme and select a preset dark or light tooltip theme.
    - [x] If an override default dark or light theme is provided, it will attempt to use it instead, but if it fails, it will fallback to the defaults.
    - [x] If loading of defaults fail, no theme will be provided.

- [x] Provide basic link detection (think Github Flavored Markdown).

- [x] Enable admonitions extension

- [x] Enable attribute lists extension

- [x] Enable description list extension

- [x] Provide inline code highlighting and nestable fenced block code highlighting.

- [x] Provide smart em and bold (think Github Flavored Markdown) on either `*` or `_` and not on the other.  This way it can be easy to get smart functionality and mid word functionality.  This should be similar to how Python Markdown functions by default.

- [x] There may not be any other extensions that would be needed, but look into or develop more Python Markdown extensions as necessary.

- [x] API
    - [x] Provide a call to generate a popup. It should allow for the disable of markdown, provide access to the parameters of the underlying Sublime popup call.  It should allow for the overriding of the CSS and the appending of additional CSS.
    - [x] Provide a call to update a popup, it should take same parameters as show_popup, but it wont pass any parameters beside content down to the Sublime update call as it takes no other parameters.
    - [x] Call to hide popup.
    - [x] Call to get css: comments striped, carriage returns removed, etc.
    - [x] Call to clear the cache.

- [x] Testing
   
