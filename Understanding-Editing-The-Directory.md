# Understanding Editing the Directory

This overview describes how to edit the directory, understanding the parts of the directory, and how to save those changes so the site is updated.

## The Editor and Folders

To start with, on the main directory GitHub page:

![Screenshort of the repo for Crafting with Colour](/img/Repo-Main-Page.png)

Click the ```.``` key on your keyboard.  This will change the site to a Code Editory page:

![Screenshot of the Visual Web Editor version of the GitHub repo](/img/CodeEditor-Main-Page.png)

In the panel area marked **EXPLORER**, you'll see the files and folders, just like on your local computer system.

The parts of the repo that are most important for this guide are the following:

![Zoomed in view of GitHub Explorer panel, with the 'content', 'static' and 'config.toml' entries highlighted](/img/CodeEditor-FolderLabels.png)

The **content** folder is where the **Pages** of the website are created from.

The **static** folder contains the image (**img**) folder where pictures on the site live.

The **config.toml** contains **Settings** about the site.

## The Content/Pages Folders

All of the site's pages live in the Content folder.  There are two types of pages:

* sections
* the directory

![VSC Explorer, with content expanded.  There is an about folder, which is highlighted, and within it is an index.md file.  There is a folder named 'directory' that contains a file named janey-laney.md](/img/Folder-Parts.png)

#### Sections

Each folder right underneath the **content** folder will be treated as a **Section**, with an **index.md** inside of it.

#### Directory

The **directory** folder does not contain an index.md, but instead contains each 'entry' in the directory.  

> *Author recommentation: I would advise you name each file the name of the person, and the ".md" ending is required.*


### Understanding a Directory Entry

When you select a directory entry file, you'll see it opens the file in the right-side panel:

![](/img/Entry-Overview.png)

The entry file contains two main parts:

* Page Settings - this tells the site about how to display the entry, how to tag and categorize it, and more
* Page Content - this section of is the main body of the page, formatted in Markdown.


### Understanding Page Settings

To better see how each line in the settings section connects to the resulting page in the current theme, here's a map:

![A side by side image of the code editor of the entry and the resulting web page, showing numbers to match lines to the rendered part. Mapping is described below.](/img/Entry-Parts.png)

The `+++` at the beginning (line 1) and end of the settings area lets the site engine know that this area is the **Page Settings** area.

Between the plus marks, we have:
2. title - this is the main Title of the entry at the top of the page, and is also used in listings throughout the site
3. description - this is like a 'subtitle' that will be displayed right underneath the title and should be a descriptive summary
4. author - this will be displayed in the upper-right corner
5. date - this is a manual entry of what date you'd like the entry to be displayed as being added (or could also be when last updated -- editor discretion)
6. tags - a list of tags you want to apply.  Creators can be browsed by tags
7. categories - a list of categories you want to apply.  Creators can be browsed by categories
8. the images section contains both the source path of the image file, along with the *alt text* to use for screen readers

