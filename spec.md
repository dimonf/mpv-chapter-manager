INTERFACE:

Commands in normal playback mode:
  * 1. set start time. 
    A marker in OSD corner indicates that the end time of the current chapter is expected. Playback pauses upon pressing '1' and then can be continued
  * 2. set end time
    Playback pauses. The marker disappears. A dialog opens for
    * chapter's title
    * chapter's tag
  * 3. loop mode toggle
  * p. show loop entries (enters loop-entries mode)

The plugin main menu:
  * s. save chapters to xml sidecar file
  * r. read chapters from xml sidecar file. 
       User confirms path to the xml file, which by default bears name of the played video file + '.xml' extension
  * -/+ change OSD font size
  * ESC hide

loop-entries mode menu:
  * w. duplicate highlighted chapter
  * x. delete entry by index
  * m. toggle "selected" by index
  * r. rename entry by index
ESC hide




Chapter filtering
 Filter can be applied interactively and at the start of MPV via arguments.

Playing mode
  MPV plays chapters, ignoring end point. Some chapters don't have end point at all. The end point is either of two:
  - the starting point of the next chapter or the end of file, in case the current chapter is the last one.
  - the length of chapter without end point is limited by config setting, 5 min by default


Tags
 Tags are assigned at chapter and whole file level. Tagging supports multiple values, assigned to single tag, e.g. for single chapter: place=sea,place=NY. There is pluggable adapter to external application, which returns list of suggested values for autocmpletion.

Persiting metadata
Chapters can be stored within an MKV video file or as a sidecar file in matroska XML format:
  * if current file is of MKV format, user has choice to store chapters/tags data into the file or as a sidecar XML file
  * other types of video files remain intact; only sidecar XML file can be written
Chapters are updated at the time of video file loaded. A sidecar XML metadata can be loaded interactively, which replaces existing chapters.

NOTES:
1. Only MKV video files can be modified with chapters metadata because of:
  a) only mkvtoolnix can amend metadata in large media files without re-writing it
  b) only matroska format allows tags assigning to individual chapters
