# Welcome to the chromosome-browser wiki!

This re-hash of yulvil's chromosome browser was made primarily to help in the comparison of two sets of segment data.

Although you can load three, certain features are tuned to two sets.

I have my own segment data (downloaded from myHeritage) and my distant cousin's segment data, also downloaded from myHeritage (both tests were done with Ancestry and uploaded).

By loading both segment sets into the browser, we can see how our common matches relate.

All data is processed in the browser, not on any server.

# Basic operation:

Loading data:

![image](https://user-images.githubusercontent.com/3137332/191193553-95cb28dd-07ed-47eb-8ffe-94bfbd2fcd48.png)

Download and unzip the segment data, drop the segment data (e.g. `Your Name DNA Matches shared segments August 23 2022-yy-xxxxxx.csv`) into the first drop box. (may take a few seconds).

Download and unzip a matches list if you want to access trees direct from within the chromosome browser (e.g. `Your Name DNA Matches list August 14 2022-yy-xxxxxx.csv`), and drop in the same box.

(multiple files can be dropped together... and if you have the segments list of someone to compare to to drop as well, even better).

Edit notes about the data as required (notes will pre-populate with the filenames of dropped files).

If you are not in the UK, enter your Ancestry hostname now (e.g. www.ancestry.com for the us, www.ancestry.com.au for Aus).

Click on Save or SaveAs to save the combined data as a file on your computer.

Note that with a Matches List, you will be able to visit myHeritage trees directly, as this contains links to their tree.  The tree person count is also available, and appears in the hover data, and segments for kits which have trees are marked with a # sign in the browser.

If you want to clear the data to start again or look at different data, simple refresh the page.

For use with two segment lists, at this point I would normally go to `Display` and select `Active kit` to be `common-xxx-yyy`, showing only segments belonging to kits from the matches which are common to both source kits for which you have segment data.

![image](https://user-images.githubusercontent.com/3137332/191194130-da1fff28-a4d2-4e36-86c8-3b562b7fd836.png)

If you want to access advanced Ancestry features like searching your matches for surnames, In the Data page, enter ancestry DNA kit IDs against the source kits.


# Segment/kit information

Click on a segment to bring up the kit/segment details and operations dialog.

![image](https://user-images.githubusercontent.com/3137332/191194621-861024d0-5d31-4e80-b38e-96c201208220.png)

Here you can make notes against a kit (e.g. paste a link to an Ancestry tree, for example).

If you can establish an Ancestry kit ID, you can enter it here for added Ancestry links functionality.

If you can establish a GEDMatch kit ID, you can enter it here for reference.



You can also perform various highlighting/un-highlighting operations:

`All Kit Matches` - this will act on all segments in all kits which share where a segment overlaps with a segment from this kit.

`All Seg Matches` - this will act on all segments which overlap with this kit.

`All` - this will act on ALL segments from ALL kits.

`All Kit` - this will act on all segments for this kit.

`This Seg` - this will act on this segment only.

In this way, with a few clicks, you can highlight segments which belong to kits you may be interested in, and un-highlight segments which you are not interested in today.

myHeritage link features: view tree, review match.

Ancestry links: Member Search, Matches Name search, Matches Surname search (links next to surnames). (Matches search and Matches Surnames search requires that you enter an Ancestry kit ID for the source kit).

# Display

If you have loaded multiple segment lists, then likely you will want to select 'Active Kit' to 'all' or 'common-XXX-YYY'.  'all' shows segments from all loaded data.  'common' shows only segments from kits which are shared between two loaded segment files.

Once you have highlighted a set of segments, you can then use 'Show Segments' to show only the highlighted segments.

(Note: if you change highlighting, you may need to swap 'Show segments' back and forth to hide unhighlighted segments again).

The other Display options are fairly explanatory.

# save your state.

Click on Save or SaveAs to save the data and state of ChromBrowser.  It saves as a .gz compressed file containing a .json.

The saved file may be dropped into a fresh session to restore your state/analysis, or a recent file may be loaded by clicking on the relevant button in the Data menu.

# ideas about use

if you have two segment lists from person A and person B who are related:

1/ segment matches between them are obvious - they contain the same DNA

2/ segment matches from person A which overlap but start or end outside of a segment which matches person B will indicate that that segment of person A DNA is still from a common ancestor, just that person B's DNA split at that point.

3/ is it possible to 'build' a DNA kit which includes MORE DNA from a specific common ancestor that a single DNA kit contains, and so then using this constructed kit, get better matches with others on sites like Ancestry/myHeritage?  e.g. using DNA from siblings, is it possible to create most of a father's DNA, and most of a mother's DNA separately? (in my case, we're looking for ancestors of my gggrandfather - the DNA is a little thin).

4/ dna segments which start or end inside a segment which is common to person A and person B, and have the SAME start or end point as other matched segments:  the start/end point represents a single DNA split, and so this split represents a single birth.  However, initially I thought this must have occurred BEFORE the common ancestor of person A and person B, but of course it could have occurred down some other DNA line from above the common ancestor, and so the birth it represents could be a common ancestor of the matched segments kits, and not a common ancestor of person A and person B.  So no I'm unsure of the utility of start/end segment comparison.

5/ the ability to un-highlight kits and all segments they intersect with is great.  In my case I do have matches which I know are from my gggrandmother, and so can un-highlight them to leave only segments which should be matches with my gggrandfather.  However, beware.  I have at least one match which probably has segments from BOTH sides, and so un-highlighting them hides a lot of segments that I may be interested in.  I also have matched kits which appear to match from both my mother's side and my father's side - again, these are problematic.

# advanced use

Please feel free to edit the wiki to help others.

Forking, PRs, and issues very welcome.