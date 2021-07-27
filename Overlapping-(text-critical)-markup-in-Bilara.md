The problem of nested hierarchical tags is a thorny one, and one of the key reasons for preferring standoff properties. 

https://en.wikipedia.org/wiki/Overlapping_markup

Nonetheless, even if a full standoff spec for text is employed, it will still have to be converted to HTML for the web. So we need to think how to support overlapping tags now.

## legacy HTML

Consider the following case (using a paragraph from sf78 as example). Assume `<i>` tag is any sort of special text-critical markup (in this case it stands for “supplied”).

```
<p>
<i>athāyuṣmān pūrṇiko 'ciraprakrāntān saṃbahulān anyatīrthikaparivrājakān vi</i>ditvā yena bhagavāṃs tenopa<i>jagāma. upetya bhaga</i>vatpā<i>dau śirasā vanditvā, ekānte nyaṣīdat. ekāntaniṣanna āyuṣmān pūrṇiko yāvad e</i>vāsyābhūt.
</p>
```

This is unproblematic, because the inline `<i>` tags do not cross the `<p>` boundaries. (There are, to be sure, cases where markup does cross `<p>` boundaries.)

## Bilara 

For Bilara texts, when presented on the web, each segment is wrapped in a `<span class='segment'>`. In fact each segment has multiple spans, for example, “segment”, “root”, “text”. But fopr simplicity let’s just consider it wrapped in a single span.

If we divide the paragraph we get the following segments.

```
<p>
<span class='segment'><i>athāyuṣmān pūrṇiko 'ciraprakrāntān saṃbahulān anyatīrthikaparivrājakān vi</i>ditvā yena bhagavāṃs tenopa<i>jagāma.</span>
<span class='segment'>upetya bhaga</i>vatpā<i>dau śirasā vanditvā, ekānte nyaṣīdat.</span>
<span class='segment'>ekāntaniṣanna āyuṣmān pūrṇiko yāvad e</i>vāsyābhūt.</span>
</p>
```

Here the first `<i>` tag is contained within the segment, no problems. The second `<i>` tag opens near the end of the first segment, and continues into the second segment. The next `<i>` tag likewise overlaps the segment boundary.

Let’s apply some styles for fun.

```
i {
color: green; 
background-color:  beige
}
.segment {
outline:  2px dotted red;
}
``` 

If you open that up in a browser, you’ll see that it doesn’t handle it correctly. The `<i>` styles work across the segment boundaries, but the segments, surrounded by dotted outline, don’t apply where they follow a `</i>` within the segment.  Yikes!

![](https://github.com/suttacentral/demo/blob/master/Screenshot%20from%202021-07-27%2014-55-20.png?raw=true)

Here’s what the browser is doing to make this problem.

```
<p>
<span class="segment"><i>athāyuṣmān pūrṇiko 'ciraprakrāntān saṃbahulān anyatīrthikaparivrājakān vi</i>ditvā yena bhagavāṃs tenopa<i>jagāma.</i></span><i>
<span class="segment">upetya bhaga</span></i>vatpā<i>dau śirasā vanditvā, ekānte nyaṣīdat.
<span class="segment">ekāntaniṣanna āyuṣmān pūrṇiko yāvad e</span></i>vāsyābhūt.
</p>
```

As you can see, it closes the segment span before the `<i>`: `<span class="segment">upetya bhaga</span></i>vatpā<i>da`

Let’s break it some more! Add to your styles:

```
.segment{display: block}
```

Yikes! Now the `<i>` styles are broken as well. The font style and color work across boundaries, but the background color does not.

Obviously we need to create markup that is not subject to such brittleness.




