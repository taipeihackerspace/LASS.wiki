This is just an experimental wiki

I (Kai) have trouble using hackpad, so I am trying to see whether I have better luck with a wiki.

Hackpad is WYSIWYG, wikis are based on code, like Markdown.

WYSIWYG may be easier for people to use at first, but I find the experience with Hackpad not very good. And I am completely unable to edit tables with Hackpad, so in the meantime here's a table using GitHub Wiki and Markdown. I had to Google for the Markdown extension to do tables because tables do not seem to be documented on the GitHub Wiki, but they work.

This code:

    | Tables        | Are           | Cool  |
    | ------------- |:-------------:| -----:|
    | col 3 is      | right-aligned | $1600 |
    | col 2 is      | centered      |   $12 |
    | zebra stripes | are neat      |    $1 |

becomes this table:

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

This code:

    `Markdown | Less | Pretty`

    --- | --- | ---
    *Still* | `renders` | **nicely**
    1 | 2 | 3

produces this:

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3