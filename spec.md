## INTERACTIVE INTERFACE

### Commands in normal playback mode
  * 1. Add chapter. Set start time from current playback position
    A marker in OSD corner indicates that the end time of the current chapter is expected. Playback pauses upon pressing '1' and then can be continued
  * 2. set end time from current playback position
    Playback pauses. The marker disappears. A dialog opens for:
    * chapter's title
    * chapter's tag
  * 3. List editions (enters editions list mode)
  * p. show chapters of current edition (enters chapters list mode)

### editions list mode menu
  * s. save tags/editions/chapters to xml sidecar file
  * S. save tags/editions/chapters to video file metadata. Does nothing if the file is not mkv
  * r. read tags/editions/chapters from xml sidecar file. 
       User confirms path to the xml file, which by default bears name of the played video file + '.xml' extension
       All current tags/editions/chapters values are replaced
  * R. reloads tags/editions/chapters from video file metadata. Does nothing if the file is not mkv
  * -/+ change OSD font size
  * w. duplicate highlighted edition
  * x. delete edition
  * o. toggle ordered/normal edition
  * r. rename edition
  * Enter: load selected edition
  * j. select line below
  * k. select line above
  * l. go to the next page
  * h. go to the previous page
  ESC

### chapters list mode menu
    Each line describes single chapter and comprises start time, end time, title. Template is available in config
  * s. save tags/editions/chapters to xml sidecar file
  * S. save tags/editions/chapters to video file metadata. Does nothing if the file is not mkv
  * r. read tags/editions/chapters from xml sidecar file. 
       User confirms path to the xml file, which by default bears name of the played video file + '.xml' extension.
       All current tags/editions/chapters values are replaced
  * R. reloads tags/editions/chapters from video file metadata. Does nothing if the file is not mkv
  * -/+ change OSD font size
  * w. duplicate highlighted chapter
  * x. delete entry by index
  * r. rename chapter
  * T. toggle show/hide tags. 
    To show tags, each chapter line appended below with line(s), indented by empty spaces, followed by tag=value pairs, separated by comma.
    Tags and values are sorted alphabetically.
  * t. tag the chapter
    Get user input in form of 'tag_name=value' 
  * u. untag the chapter
    Get user input in form of 'tag_name=value' or 'tag_name'. The latter removes all tag_name entries/values
  * m. move the chapter.
    Enters 'move' sub-mode, in which Up and Down keys moves the chapter through the list. 'Enter' returns to the 
    'chapters list mode'
  * Enter: go to starting point of selected chapter
  * Shift+Enter: go to the end point of selected chapter. See the End Point Procedure
  * j. select line below
  * k. select line above
  * l. go to the next page
  * h. go to the previous page
ESC hide

## DETAILS

End Point Procedure
The end point is lower of two:
  - the starting point of the next chapter or the end of file, in case the current chapter is the last one.
  - the length of chapter without end point is limited by config, 5 min by default from the start point

Tags
Tagging supports multiple values, assigned to single tag, e.g. for single chapter: place=sea,place=NY. 

## TODO
Chapter filtering
 Filter can be applied interactively and at the start of MPV via arguments.

Tags
There is pluggable adapter to external application, which returns list of suggested values for autocmpletion.

Persisting metadata
Chapters can be stored within an MKV video file or as a sidecar file in matroska XML format:
  * if current file is of MKV format, user has choice to store chapters/tags data into the file or as a sidecar XML file
  * other types of video files remain intact; only sidecar XML file can be written

## NOTES

1. Only MKV video files can be modified with chapters metadata because of:
  a) only mkvtoolnix can amend metadata in large media files without re-writing the whole file
  b) only matroska format allows tags assigning to individual chapters
