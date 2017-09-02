### Notation and definitions
In what follows, angle brackets are used to specify placeholders (e.g. `<tagname>`), `r"…"` is used to specify regular expressions and words that satisfy them. 

*EOL* is `r"\n|\r\n"` (i.e. any of `\n` or `\r\n`). *Line* is a sequence of symbols that terminates with unescaped (see below) EOL or end of document and does not contain other unescaped EOLs. *Indent* of a line is a number of whitespaces at the beginning of the line, before first non-space (`r"\S"`) character. Tabs are forbidden at the beginning of a line (just like in YAML).

### Syntax
#### Special characters
The following characters have special meaning:

1. **Tag beginning character.** This character is used to mark the beginning of any tag. By default it is backslash `\`
(like in LaTeX), but can be configured to any other character. If you need to enter this character literally, you have 
to escape it with the same character (like `\\`). You can also escape other special characters listed below and EOLs with *tag beginning character*.
2. **Separator character** is used to separate the *rest of line* of *block tag* or square-bracket *inline tags* contents (see below). By default it is pipe `|`.
3. Opening and closing brackets: `{`, `}`, and `[`, `]`, used to indicate the content that belongs to *inline tags*, see below.

In the documentation we will use the default values of *tag beginning character* (`\`) and *separator character* (`|`).

#### Tags
Document is a representation of a tree which internal nodes are *tags* and leaves are tags or strings. Specifically, every tag's content is ordered list of strings and tags.

To define *indentml dialect* one have to specify set of allowed tags (allowed block tags and allowed inline tags, see below) together with tag beginning character and separator character. By convention, dialect-defined tag names should not begin with underscore `_` as it is reserved for internal uses (like `_root` or `_item` tags).

*Parsing* is a translation from indentml dialect markup to internal tree representation. For the sake of documentation, parsed document can also be represented as attribute-free XML.

Two types of tags exist in markup: *block tags* and *inline tags*. They are equivalent in the resulting tree. However, sets of allowed block tags and inline tags can be different in the definition of dialect.

#### Block tags
##### Grammar

    \<tagname><rest of line>
        <tag contents line 1>
        <tag contents line 2>
        ...
        <tag contents line N>
    <non-tag line>

Here `<tagname>` is a sequence that satisfy regex `r"([^\s\{\[\|\&\\]+)"`, `<rest of line>` must be either empty or begin with `r"[\s\\\|]"`; in the latter case prefix `r"\s*"` must be ignored during parsing. `<tagname>` must belong to the set of allowed block tags, otherwise line `\<tagname><rest of line>` is treated as ordinary line, not as the beginning of a tag.

Indent of `<tag contents line k>` must be equal or greater then indent of `<tag contents line 1>`.

`<non-tag line>` is optional (current tag may be the last element of the document). If `<non-tag line>` exists, its indent must be equal to or less then indent of line `\<tagname><rest of line>`.

##### Examples
Let `allowed_tags={'tag'}`. The following markup is valid:

    \tag Rest of line
        First line
        Second line
    Non-tag line

The following markup is invalid:

    \tag Rest of line
        First line
       Second line
    Non-tag line

Here `Second line`'s indent is less then `First line`'s and thus it is invalid markup, parse error must be thrown.

##### Parsing: empty `<rest of line>`
For every block tag, all `<tag line k>` lines are dedented by *m* characters, where *m* is indent of `<tag contents line 1>`, then attached to tag `<tagname>`, then parsed recursively.

##### Examples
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

##### Parsing: non-empty `<rest of line>`
If non-empty `<rest of line>` provided, the following transformations are done before parsing. First, let us decompose `<rest of line>` in the following way (here and below we use regex notation to construct new grammars from already described; the resulting grammar can be non-regular):

    <rest of line> = (<CHUNK><SEPARATOR>)*<CHUNK>

where `<SEPARATOR>` is separator character and `<CHUNK>` is a substring with the following property: if it contains the beginning of inline tag (see below), it contains the whole inline tag with its contents (e.g. `<CHUNK>` cannot be equal to `\inlinetag{test` provided that `inlinetag` is allowed inline tag).

Every chunk is decomposed in the following way:

    <chunk> = (?<TAG FREE TEXT>)(<BLOCKTAG>|<INLINETAG>(?<TAG FREE TEXT>))*

where `<TAG FREE TEXT>` does not contain valid block or inline tags, `<INLINETAG>` is valid inline tag with contents and

    <BLOCKTAG> = <tag beginning character><tagname><TAG FREE REST OF LINE>

where `<TAG FREE REST OF LINE>` does not contain valid block or inline tags.

Then `<chunk>` is replaced with several lines, each line is one of the elements described above: `<TAG FREE TEXT>`, `<BLOCKTAG>` or `<INLINETAG>`.

The resulting lines from the first chunk are prepended to `tag`'s contents before `<tag contents line 1>`.

If there are more than one chunk present, for every chunk beginning with the second one, its own tag `\_item` is created. The content of the corresponding chunk is attached to its `\_item` tag. Then all `\_item` tags are attached to the current tag, after the content of the first chunk.

If there's more than one chunk present, tag must contain only `<rest of line>` part, so `<tag contents line 1>` must not exist.

##### Examples

Let `allowed_tags = {'image', 'src', 'width'}`.

Markup:

    \image \src http://example.com \width 100%
        Some image

Is equivalent to
    
    \image
        \src
            http://example.com
        \width
            100%
        Some image

Let `allowed_tags = {'a'}`.

Markup

    \a http://example.com | some example
    
is translated to

    \a
        http://example.com
        \_item
            some example
        
This allows to add simple list-like structures without much efforts.

Let `allowed tags = {'keywords'}`

Markup

    \keywords | linear | dimension-one | autonomous

is translated to

    \keywords
        \_item linear
        \_item dimension-one
        \_item autonomous

Let `allowed_tags = {'foo', 'bar'}`

Markup

    \foo Hello \bar World

is translated to

    \foo
         Hello
         \bar 
             World

Markup

    \foo Hello | Brave \bar New World

is translated to

     \foo
         \_item
             Hello
         \_item
             Brave
             \bar
                  New World

Markup

    \foo Hello | World
        This is a test

is invalid

Markup

    \foo Hello \bar[a|b] World

is translated to

    \foo
        Hello 
        \bar[a|b]
         World

Let `allowed_tags = {'foo', 'bar', 'baz}`

Markup

     \foo \bar Hello \baz[a|b] World

is translated to

     \foo
         \bar Hello 
         \baz[a|b]
          World

#### Inline tags
Inline tags are started with *tag beginning character* and ended by bracket: `{` or `[`. Type of bracket affects the 
processing. *Tag contents* is everything between its opening bracket and corresponding closing bracket. 
It can spread over several lines — in this case all physical lines are joined into one logical lines (i.e. all linebreaks are treated as if they were escaped).

Brackets (of the same kind) inside the tag should be either balanced or escaped.

For example,

    This is \tag{with some {brackets} inside}
    
is valid markup: the contents of tag `tag` will be `with some {brackets} inside`.

##### Square bracket inline tags
The content of tags with square brackets are processed just like the first line of a block tag.

For example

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

Another example:

    \ref[Theorem\nonumber|thm:existence]
    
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

If a line has an indent that is less than *base indent*, it MUST be equal to the indent of one of open block tags. Than     
all the tags up to that one (including that one) will be closed.

For example, the following is forbidden:

    \code
        some string with indent 4
      some string with indent 2


It is possible to use any indent values but multiples of 4 are recommended (like [PEP-8](https://www.python.org/dev/peps/pep-0008/)).