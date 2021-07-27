Bilara segment numbers use a threefold numbering system. 

>This spec only considers the normal cases; exotic instances usually happen because of trying to reconcile with an older system.

```
text-uid:major-segment-number.minor-segment-number
```

Eg. `mn23:4.6`.

## text uid

This is always the canonical ID of the sutta. Usually it is the same as the file name, and is always the same as the `id` in the `<article>` tag. 

>The `text-uid` is only different from the file name if it is a "debaked range sutta". In this case each sutta has it's unique number, while the file name expresses the range of numbers. But this is rare, don't worry about it!

## major-segment-number

This is incremented based on the structural elements of the text, primarily paragraphs. But it also includes lists, so the increment occurs on:

```
<p>
<ol>
<ul>
<dl>
```

## minor-segment-number

This is a simple increment. 

## headings

Headings are a special case. Since they do not occur in root texts, and are usually omitted from paragraph number counts, we assign them a zeroth level number.

1. The main title of the sutta is inside a `<header>` tag at the top of the page. Segments inside the `<header>` are assigned `0.1`, `0.2`, `0.3` etc.
2. Subheadings may take `<h2>`–`<h6>`. They pertain to the following paragraph, so always take the zeroth level of the *subsequent* paragraph. An `<h2>` heading before `mn23:3.1` would therefore be `mn23:3.0`.