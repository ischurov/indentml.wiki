### Syntax
#### Special characters
The following characters have special meaning in **indetml**:

1. **Tag beginning character.** This character is used to mark the beginning of any tag. By default it is backslash `\`
(like in LaTeX), but can be configured to any other character. If you need to enter this character literally, you have 
to escape it with the same character (like `\\`). You can also escape other special characters listed below with *tag beginning character*.
2. **Separator character** is used to separate the *rest of line* which contains *block tag* or square-bracket *inline tags* (see below). By default it is pipe `|`.
3. Opening and closing brackets: `{`, `}`, and `[`, `]`, used to indicate the content that belongs to *inline tags*, see below.
4. Linebreaks are significant. **End of line** character is any of `\n` or `\r\n`. You can escape them like `\\n` to avoid special meaning.

In the documentation we will use default values of *tag beginning character* (`\`) and *separator character* (`|`).

#### Notation
In what follows, angle brackets are used to specify placeholders (e.g. `<tagname>`), `r"…"` is used to specify regular expressions.

*Indent* of a line is a number of whitespaces at the beginning of the line, before first non-space (`r"[^\s]"`) character. Tabs are forbidden at the beginning of the line in **indentml** (just like in YAML).

#### Block tags
##### Grammar

    \<tagname><rest of line>
        <tag contents line 1>
        <tag contents line 2>
        ...
        <tag contents line N>
    <non-tag line>

Here `<tagname>` is a sequence that satisfy regex `r"([^\s\{\[\|\&\\]+)"`, `<rest of line>` must be either empty or begin with `r"\s+"`; in the latter case space-prefix must be ignored during parsing.

Indent of `<tag contents line k>` must be equal or greater then indent of `<tag contents line 1>`.

`<non-tag line>` is optional (current tag may be the last element of the document). If `<non-tag line>` exists, its indent must be equal to or less then indent of line `\<tagname><rest of line>`.

##### Examples
Valid markup:

    \tag First line
        Second line
        Third line
    Non-tag line

Invalid markup:

    \tag First line
        Second line
       Third line
    Non-tag line

Here `Third line`'s indent is less then `Second line`'s

##### Parsing: empty `<rest of line>`
All `<tag line k>` lines are attached to tag `<tagname>`, then parsed recursively.

Block tags are typed at the beginning of the line, possibly after several spaces that mark *indent* of a tag.  
Block tag starts with *tag beginning character* and ends with the whitespace or newline character. All the lines below the block tag
which indent is greater than tag's indent are appended to the tag. Tag is closed on dedent. E.g.

    \tag
        Hello
        \othertag
            I'm indentml
        How are you?
    I'm fine
    
will be translated into the following XML tree:

    <tag>Hello
    <othertag>I'm indentml
    </othertag>How are you?
    </tag>I'm fine

The *rest of a line* where block tag begins will be attached to that tag either, but it is handled a bit differently
if it contains other valid block tags or a *separator character*. Every block tag begins new line.
For example:

    \image \src http://example.com \width 100%
        Some image

Is equivalent to
    
    \image
        \src
            http://example.com
        \width
            100%
        Some image

If *separator character* presented, the line is splitted by this character and every part is attached to its own `_item` tag. For example:

    \a http://example.com | some example
    
Is translated to

    \a
        \_item 
            http://example.com
        \_item
            some example
        
This allows to add simple list-like structures without much efforts.

Tag name doesn't necessary should be valid Python identifier, e.g. one can introduce markdown-style header tags like

    \### I'm header of 3'd level
    \#### And I'm header of 4'th level

Tag name cannot contain space-like characters, opening brackets `{` and `[`, separator character (default `|`) 
and ampresand `&` (as it is used internally to escape special characters). By convention, tag name should not begin with 
the underscore `_` as it is reserved for internal uses (like `_item` tags).

#### Inline tags
Inline tags are started with *tag beginning character* and ended by bracket: `{` or `[`. Type of bracket affects the 
processing. Tag contents is everything between its opening bracket and corresponding closing bracket. 
It can spread over several lines, however it is forbidden to open new block tags inside inline tags (but it is possible
to do so with special processing of square brackets, see below).

Brackets (of the same kind) inside the tag should be either balanced or escaped.

For example,

    This is \tag{with some {brackets} inside}
    
is valid markup: the contents of tag `tag` will be `with some {brackets} inside`.

#### Square bracket inline tags
The content of tags with square brackets are processed just like the first line of a block tag.

For example

    Look at \a[Wikipedia, free encyclopedia\href http://ru.wikipedia.org].
    
Is equivalent to

    Look at
    \a
        Wikipedia, free encyclopedia
        \href
            http://ru.wikipedia.org

Another example:

    \ref[Theorem\nonumber|thm:existence]
    
Is equivalent to
    
    \ref
        \_item 
            Theorem
            \nonumber
        \_item 
            thm:existence
 
There is no difference between block tags and inline tags in terms of resulting tree.

#### Allowed tags
Only those tags are processed that are explicitly *allowed*. There are two sets defined: allowed block tags and allowed inline tags.
The sequences that look like tags but are not in the appropriate set is considered as simple text.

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