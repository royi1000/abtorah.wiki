`<node n="בראשית" en="Genesis" i="1" chaps="50" lang="both" level="1"/>`
* in toc.xml Gensis `i=“<json id>”` level - number of hierarchy,
* if level is 0 open the file and show it (no chapters) file format = `<i>.<he|en>.json`
* if level is 1 (like our example) chaps indicate chapter *max* length
there might be *different en and he chapter length* and the code should handle it 
file format : `<i>.<chapter>.<he|en>.json`
* if level = 2 then 2 levels, chaps will indicate only the first one the other level might have different length for each Volume
file format : `<i>.<volume>.<chapter>.<he|en>.json`
* currently chapters and volumes are shown as number (or Hebrew gimatry) in TOC,
in main.json the key "book_section_type" indicate the "chapter name of each level" id
for example Genesis has the id of 1 (i="1" in toc.xml), in "book_section_type" key 1  point to 0 ("1": 0),
the item in index 0 under key "section_types" is `[["Chapter", "Verse"], ["\u05e4\u05e8\u05e7", "\u05e4\u05e1\u05d5\u05e7"]]`
with means the level 0 is chapter and level 1 is Verse

* in main.json there is more needed data:
“commentary” is mapping between book and it’s commentary’s.
in our example we can see that key “1" has key 48 `"commentary"= {"1" : {"48": 1} }` as one of his values
48 - is json id and 0 is commentary type (you can ignore it)
you can translate the commentary (for showing in the text) using “hebrew_index” for hebrew name and “books_index” for english names
* in the menu you should show specific commentary switch only if it’s exist for this chapter, for example if all lists in he and en are empty it shouldn’t be visible
* please note the the json data might be list, or list of lists or list of list of list,
in the near future I’ll give the info when specific paragraph should be numbered (like Bible verses for example) and when not (for example regular book when every item in list represent line)
