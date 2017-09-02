*Version: 0.2*

### Notation and definitions
In what follows, angle brackets are used to specify placeholders (e.g. `<tagname>`), `r"…"` is used to specify regular expressions and words that satisfy them. 

*EOL* is `r"\n|\r\n"` (i.e. any of `\n` or `\r\n`). *Line* is a sequence of symbols between too unescaped (see below) EOLs or beginning of document / end of document that does not contain other unescaped EOLs. *Indent* of a line is a number of whitespaces at the beginning of the line, before first non-space (`r"\S"`) character. Tabs are forbidden at the beginning of a line.

### Syntax
#### Special characters
The following characters have special meaning:

1. **Tag beginning character.** This character is used to mark the beginning of any tag. By default it is backslash `\`
(like in LaTeX), but can be configured to any other character. If you need to enter this character literally, you have 
to escape it with the same character (like `\\`). You can also escape other special characters listed below and EOLs with *tag beginning character*.
2. Opening and closing brackets: `{`, `}`, and `[`, `]`, used to indicate the content that belongs to *inline tags*, see below.

In the documentation we will use the default values of *tag beginning character* (`\`).

#### Tags
Document is a representation of a tree which internal nodes are *tags* and leaves are tags or strings. Specifically, every tag's content is ordered list of strings and/or tags.

To define *indentml dialect* one have to specify a set of allowed tags (allowed block tags and allowed inline tags, see below) together with tag beginning character. By convention, dialect-defined tag names should not begin with underscore `_` as it is reserved for internal uses (like `_root` or `_item` tags).

*Parsing* is a translation from indentml dialect markup to internal tree representation. For the sake of documentation, parsed document can also be represented as attribute-free XML.

Two types of tags exist in markup: *block tags* and *inline tags*. They are equivalent in the resulting tree. However, sets of allowed block tags and inline tags can be different in the definition of dialect.

#### Block tags
##### Grammar

    \<tagname><line 0>
        <line 1>
        <line 2>
        ...
        <line N>
    <non-tag line>

Here `<tagname>` is a sequence that satisfy regex `r"([^\s\{\[\|\&\\]+)"`, `<line 0>` must be either empty or begin with `r"[\s\\\|]"`; in the latter case prefix `r"\s*"` must be ignored during parsing. `<tagname>` must belong to the set of allowed block tags, otherwise line `\<tagname><line 0>` is treated as ordinary line, not as the beginning of a tag.

Indent of `<line k>` for `k > 1` must be equal or greater then indent of `<line 1>`.

`<non-tag line>` is optional (current tag may be the last element of the document). If `<non-tag line>` exists, its indent must be equal to or less then indent of the line `\<tagname><line 0>`.

##### Examples
Let `allowed_tags={'tag'}`. The following markup is valid:

    \tag Zeroth line
        First line
        Second line
    Non-tag line

The following markup is invalid:

    \tag Zeroth line
        First line
       Second line
    Non-tag line

Here `Second line`'s indent is less then `First line`'s and thus it is invalid markup, parse error must be thrown.

##### Preprocessing: `<line 0>`
Before the parsing, if `<line 0>` is not empty, it must be moved one line below. If `<line 1>` presented, the indent of `<line 0>` must be equal to indent of `<line 1>`. Otherwise, any positive indent can be chosen.

##### Examples
Markup

    \tag Zeroth line
      First line
      Second line
    Non-tag line
    
should be converted to

    \tag 
      Zeroth line
      First line
      Second line
    Non-tag line

Markup

    \tag Zeroth line
    Non-tag line
    
should be converted to

    \tag 
        Zeroth line
    Non-tag line


##### Parsing: block tag contents
Now we assume that `<line 0>` is empty.

For every block tag, all `<line k>` lines are dedented by *m* characters, where *m* is an indent of `<line 1>`, then parsed recursively according to the algorithm below, and the resulting tree is attached to node `<tagname>`.

Lines should be processed one by one. If current line begins with block tag, this line must be preprocessed as described above. Otherwise, line should be scanned from left to right, and all characters must be added to the current tag contents, until one of the following occurs:

1. EOL or EOF.
2. block tag.
3. inline tag.

If EOL occurred, we should proceed to the next line.

If block tag occurred (not at the beginning of the line), let us call it *second block tag*. The rest of the line should be scanned again until EOL/EOF or other block tag (call it *third block it*) reached. Everything in between must be added to second block tag, then we have to proceed where stopped. During scanning we must skip any inline block tags with its contents.

If inline tag occurred, the end of its content should be located (possibly several lines below), inline tag must be parsed with the appropriate algorithm (see below) and added to the tree, then the processing must be continued just after the end of inline tag contents.


##### Examples without inline tags
Let `allowed_tags = {'tag', 'othertag'}`.

Markup:

    \tag
        First line
        Second line
    Non-tag line

Tree:

    <_root><tag>First line
    Second line
    </tag>Non-tag line</_root>

Markup:

    \tag
        Hello
        \othertag
            I'm indentml
        How are you?
    I'm fine
    
Tree:

    <_root><tag>Hello
    <othertag>I'm indentml
    </othertag>How are you?
    </tag>I'm fine</_root>

Markup:

    \tag
        \othertag
            I'm indentml
    Bye

Tree:

    <_root><tag><othertag>I'm indentml
    </othertag></tag>Bye</_root>

Markup:

    \tag
      Hello
         World

Tree:

    <_root><tag>Hello
       World</tag></_root>

Notice three whistespaces before `World`: line `Hello` has indent 2 and line `World` has indent 5, so after parsing line `World` has indent 5-2=3.

Now let `allowed_tags = {'image', 'src', 'width', 'label', 'credit'}`.

Markup:

    \image \src http://example.com \width 100%
        Some image \label fig:first \credit Author

Is equivalent to
    
    \image
        \src http://example.com
        \width 100%
        Some image
        \label fig:first
        \credit Author

##### Parsing: inline tags

Inline tags are of the form:

    \<tagname>{<argument 0>}{<argument 1>}...{<argument N>}

or
    
    \<tagname>[<argument 0>][<argument 1>]...[<argument N>]
    
All arguments except `<argument 1>` are optional. Arguments can spread over several lines. Brackets used to mark arguments can be used inside argument content but have to be either balanced or escaped.

For example,

    This is \tag{with some {brackets} inside}
    
is valid markup: the contents of tag's `<argument 0>` will be `with some {brackets} inside`.

    This is \tag{with some onbalanced \{brackets\}\} inside}

is also valid.

The content of `<argument 0>` is parsed as tag content and attached to `<tagname>` tag. If argument spread over several lines, these lines are merged into one long line before parsing (i.e. all EOLs are escaped).

The content of `<argument k>` for `k > 0` is parsed in the same way as `<argument 0>`, but attached to its own `\_item` tag that in turn attached to `<tagname>` tag.

##### Examples with inline tags

Let `allowed_tags = {'a', 'href'}`.
Markup

    Look at \a[Wikipedia, free encyclopedia\href http://ru.wikipedia.org].
    
Is equivalent to

    Look at
    \a Wikipedia, free encyclopedia \href http://ru.wikipedia.org

that in turns is equivalent to

    Look at
    \a
        Wikipedia, free encyclopedia
        \href
            http://ru.wikipedia.org

Let `allowed_tags = {'ref', 'nonumber'}`. Markup

    \ref[Theorem\nonumber][thm:existence]
    
Is equivalent to
    
    \ref
        Theorem
        \nonumber
        \_item 
            thm:existence

#### Indents and whitespaces
Indent of the first line after the block tag is a *base indent* of this tag. All lines that belong to tag will be stripped 
from the left by the number of leading whitespaces that corresponds to the base indent. The rest of whitespaces will be preserved.

For example:

    \pythoncode
        for i in range(1, 10):
            print(i)

Here the contents of `pythoncode` tag is 

    for i in range(1, 10):
        print(i)

Note four whitespaces before `print`.

If a line has an indent that is less than *base indent*, it MUST be equal to the indent of one of open block tags. Then     
all the tags up to that one (including that one) will be closed.

For example, the following is forbidden:

    \code
        some string with indent 4
      some string with indent 2


It is possible to use any indent values but multiples of 4 are recommended (like [PEP-8](https://www.python.org/dev/peps/pep-0008/)).