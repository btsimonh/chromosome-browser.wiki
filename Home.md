# Welcome to the chromosome-browser wiki!

This re-hash of yulvil's chromosome browser was made primarily to help in the comparison of two sets of segment data.

Although you can load three, certain features are tuned to two sets.

I have my own segment data (downloaded from myHeritage) and my distant cousin's segment data, also downloaded from myHeritage (both tests were done with Ancestry and uploaded).

By loading both segment sets into the browser, we can see how or common matches relate.

All data is processed in the browser, not on any server.

# Basic operation:

Download and unzip the segment data, drop the segment data into the first drop box. (may take a few seconds).

Download a matches list if you want to access trees direct from within the chromsome browser, and drop in the third box.

# Highlighting

Right clicking on a segement allows you to highlight ALL segments for that 'kit' and ALL segments which intersect with that kit

Right clicking on a segement allows you to un-highlight ALL segments for that 'kit' and ALL segments which intersect with that kit except for segments from the first loaded kit.

You can also highlight or unhighlight just complete kits, or just segments which intersect with a single segment, or indeed ALL segments.

In this way, with a few clicks, you can highlight segments which belong to kits you may be interested in, and un-highlight segments from you are not interested in today.

Right click also gives other options, like direct Ancestry member search, direct view tree in myHeritage, and direct review match in myHeritage.

# Display

If you have loaded multiple segment lists, then likely you will want to select Active Kit to 'all' or 'common'.  'all' shows segments from all loaded data.  'common' shows only segments from kits which appear in both the loaded segment lists.

Once you have highlighted a set of segments, you can then use 'Show Segments' to show only the highlighted segments.

The other Display options are fairly explanatory.

# save your state.

Download Data - downloads a data.json.gz with your current data including highlights (but not display configuration).

The downloaded file may be dropped into a fresh session to restore your state/analysis.


# ideas about use

if you have two segment lists from person A and person B who are related:

1/ segment matches between them are obvious - they contain the same DNA

2/ segment matches from person A which overlap but start or end outside of a segment which matches person B will indicate that that segment of person A DNA is still from a common ancestor, just that person B's DNA split at that point.

3/ is it possible to 'build' a DNA kit which includes MORE DNA from a specific common ancestor that a single DNA kit contains, and so then using this constructed kit, get better matches with others on sites like Ancestry/myHeritage?  e.g. using DNA from siblings, is it possible to create most of a father's DNA, and most of a mother's DNA separately? (in my case, we're looking for ancestors of my gggrandfather - the DNA is a little thin).

4/ dna segments which start or end inside a segment which is common to person A and person B, and have the SAME start or end point as other matched segments:  the start/end point represents a single DNA split, and so this split represents a single birth.  However, initially I thought this must have occurred BEFORE the common ancestor of person A and person B, but of course it could have occurred down some other DNA line from above the common ancestor, and so the birth it represents could be a common ancestor of the matched segments kits, and not a common ancestor of person A and person B.  So no I'm unsure of the utility of start/end segment comparison.

5/ the ability to un-highlight kits and all segments they intersect with is great.  In my case I do have matches which I know are from my gggrandmother, and so can un-highlight them to leave only segments which should be matches with my gggrandfather.  However, beware.  I have at least one match which probably has segments from BOTH sides, and so un-highlighting them hides a lot of segments that I may be interested in.  I also have matched kits which appear to match from both my mother's side and my father's side - again, these are problematic.

# advanced use

If you are using a myHeritage segments list, you can edit it to 'pre-configure' actions to occur on load.

by adding lines like this to one of the CSV files:

```
action,<kit ID like D-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX>,<name for conveince>,,,,,,,,highlight
action,<kit ID like D-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX>,<name for conveince>,,,,,,,,unhighlight
action,<kit ID like D-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX>,<name for conveince>,,,,,,,,highlight
action,<kit ID like D-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX>,<name for conveince>,,,,,,,,ignore
```

you can cause highlighting to occur on load.  After loading DNA segment data, the action are performed in order.

Please feel free to edit the wiki to help others.

Forking, PRs, and issues very welcome.