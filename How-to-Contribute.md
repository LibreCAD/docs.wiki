There are a few ways to contribute, in order of difficulty:
     - simple text via the forum or email (easiest - leave it to the authors' to sort out the formating and integration)
     - via the wiki (supports images and some layout - as above)
     - restructuredtext via github (difficult - need to know git, github, markup language (restructuredtext), the documentation and writing standards

# Documentation Standards

Note: The standards are specifically for document contributions via GitHub using the "restructuredstext" (markup language supported by "Read the Docs", RtD).  The RtD LibreCAD doc site has configured to in a particular way, so following these standards is important.  If these standards are not maintained it could break the site or make it more difficult to support revisions.

- The structure (layout / sections) of the site have been established. New sections would need to fall into on of the existing top-level section (About, Getting started, etc).  See User Manual.  If a new section is required, it can be discussed on this forum.
- Each top-level section contains a sub-index (index.rst).  The top-level section and the sub-index combines to form the menu structure seen on the left side of the web page and index in the other forms (epub, pdf).
- Level 1 sections (Drawing Setup, Blocks, ...) are contained in a single restructured text file (.rst).  These are linked to the index.rst file.  Each file contains:
   - a label identifying the version of LibreCAD  (.. User Manual, LibreCAD v2.2.x)
   - a section heading underlined with equal signs (====).  Note: There can be only one Level 1 section heading per file and it needs to be at the top of the file.
   - a label preceeding the section heading (..section-name:)
- Level 2 sub-sections (Scale, Attributes, ... under Drawing Setup) are underlined with dashes (-----).  These also appear in the menu structure.
   - a label preceeding the sub-section heading (..section-name:)
- Level 3 sub-sections (Architect’s Scale (SI), ... under Scale) are underlined with tildes (~~~~~).  These are the bottom level of the menu structure.
- Level 4 sub-sections are underlined with grave accent (``````).  These do not appear in the menu structure.

- Screen captures are created from a **default install** of LibreCAD to maintain consistency as that is what everyone will start with
   - A full screen capture is from a screen size of 1280x960
   - images are pngs
   - all images go in the "images" folder

Table are formed using csv typically.  Complex table are done using gridline method (tedious at best, but more flexible - and problematic)

**NOTE: DO NOT ALTER EXISTING Level 1 or Level 2 SECTION NAMES or LABELS as these are used to create menu items or internal links.  Deviating from the standards may break things!!!**

More to follow as I think about what else I did....

## Some helpful sites:

### GitHub:
   - https://help.github.com/en

### restructuredtext:
   - http://docutils.sourceforge.net/rst.html
   - http://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html
   - https://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html

### Writing Software Manuals:
   - https://online-learning.com/five-tips-writing-user-manual/
   - https://grammar.yourdictionary.com/grammar-rules-and-tips/tips-on-writing-user-manuals.html
   - Search "Writing Software Manuals" for many other resources