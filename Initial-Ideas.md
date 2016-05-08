# Initial Ideas

## Suggestion One
> As a complete newcomer and someone who is new to using Haiku but very interested in the project, here’s how I see development of office software for Haiku. (I write it separately so that not to spoil the previously written material, and to outline my personal vision wholly).

> * I suggest “Poetry Office” as a name. Poem Office would be nice, but I don’t think it’s a good idea to mix and mess with an old, though discontinued project.
> * This should not only be a text processor. At least (and at first) a spreadsheet editor is also needed. Of course, text processor is first priority, spreadsheet second. Other elements of typical office suits are rather lesser used, though a slideshow editor would be a nice improvement when the first two are settled.
> * I would suggest Poetry Verse for text editor and Poetry Cell for spreadsheets. I just came up with this so that I could easily refer to them in further text.

> Poetry Verse needs to be built from scratch, maybe using some code from existing text editors, but not just building upon them. The ultimate goal for a first usable version of Verse should be to implement support for OpenDocument Text (ODT).  Maybe not throughout 100% support, basic things at first. Only after that should doc\docx be played with. And I don’t really see any reason to bother with AbiWord format. It’s pretty much hopeless.

## Suggestion Two

> It’s important that no apps get bloated. Like, you’ve seen that diagram of open-office dependencies and modules - yikes! It’s a giant project and is to be developed step-by-step. And certainly it needs to start with Verse, because text processor is by far the most important stone in the office garden.

> 1. Initial version of Verse that edits, saves text as simple text files and odt files (without formatting, just initial odf support)
> 1. simple formatting as bold, italic, etc
> 1. gradually add functionality, but careful here, maybe some of functionality isn’t needed more often than once a month. Maybe a system of extentions is a thing to consider, but I’m not sure about this.

> All in all, I suggest a goal for Poetry Office 0.1 a Verse that can process simple text formatting and a Cell that at least provides some Sum-It functionality.