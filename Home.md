Welcome to the hello-world wiki!

# Context
(Jan 1, 2021) I have been developing commercial Windows desktops software for almost 40 years (ASM8086, C, C++, C#, SQL, etc.) I recently decided to build a personal web site for use by the globally dispersed members of my family. Nothing ambitious! Just a "few" HTML pages -- one simplified Wikipedia-like page for each member of the family and one or two pages for the family including a family-tree and news on recently events in the family.  _How hard could it be!_ 

Rather myopically I thought, after all these years of pounding the keyboard in the murky world of commercial software development, I should be able to handle it. 

Boy! was I wrong!! 
## Dev setup
To get the ball rolling, one needs at least the following:
* Domain name
* Website hosting server
* Desktop to do the work on this project
* Version control server to archive the files and change history
* Text editor to create/edit the HTML (and CSS and JS) files

### Domain name
This is a no-brainer. There are dozens of companies (including I believe GitHub) where you can get/register a domain name. There are thousands of articles on this subject, so I will not delve into any of those issues. For this wiki, I will refer to my domain name as **myfamily.com**

### Website hosting server
This can be challenging given the thousands of businesses who will host your site for a modest monthly fee. With the help of one of my colleagure, I decided to host **myfamily.com** on an Amazon LightSail's _Virtual Private Server_ (VPS) for a modest USD $4/month, which provided the following:
* 512 MB Memory
* 1 Core Processor
* 20 GB SSD Disk
* 1 TB Transfer/mo
My assumption is this would be more than adequate for my little web site.

### Desktop to do the work on this project
The VPS used to host the site **myfamily.com**, included a Virtual Desktop (hosted on a _Microsoft Windows Server 2019 DataCenter_)

### Version control server to archive the files and change history. 
Although hard-to-understand, chose _GitHub_ because the alternatives (_TFS_, _CVS_, etc.) have issues too (e.g., cost, fog, etc.).

### Text editor to create/edit the HTML (and CSS and JS) files
Although there are dozens of choices, two stood out
* _Notepad++_. Easy to use and familiar tool (old standby), has some syntax highlighting, and optionally will save previous version as a *.bak file. But no integration with GitHub.
* _Visual Studio Code_ (aka VS Code). _Looks_ like a terrific IDE but they've thrown everything but the kitchen sink into it, so it has a STEEP learning curve. Buried somewhere in it is the ability to integrate it with GitHub. Only decent article I have found that explains [how to integrate the two](https://adamtheautomator.com/visual-studio-code-github/)!

# Newbie Challenges
(Feb 13, 2021) Just signed up with Git hub today and tried to follow the **Hello World** guide that was supposed to introduce newbies like me to GitHub. Unfortunately, the guide does NOT match the UI in GitHub, so it is a little disorienting. For example in Step 5 it says "Click the green Merge pull request button" but even though I did everything in the guide, there was no sign of this "green Merge pull request button". _It took a lot of random clicking around to it to get it to appear!!!_ That said, it represents progress.

(Feb 21,2021) 
Notepad++ was good to help me focus on learning ...
## _IIS, files, folders, index.htm, etc._
* how IIS works, especially the folder specified for the site's _base_ folder is easy to setup (and change); I will refer to his folder as **x:\home**
* that it is expensive and a pain to get and install an SSL certificate; though I did learn you can get a free SSL certificate (good for 90-days) just to learn how one is installed and used.
* the relationship between _folders _and _files _on the website
* you need a file named _index.htm_ that contains the home page for the site, so that when a user types **https://myfamily.com** in his/her browser, IIS will return (and display) the contents of _index.htm_
* for all practical purposes, _every_ folder is essentially a website, albeit a tiny one. For example, if you have subfolder named _notes_ as in **x:\home\notes**, the contents of its _index.htm_ will be rendered when the URL entered is **https://myfamily.com/notes** or **https://myfamily.com/notes/**
* that you should have a file named _index.htm_ in _every_ folder, or the browser will display the files (and subfolders) in that folder, just as if you had navigated to **x:\home\notes** in _Windows File Explorer_

## _HTML and Notepad++_
* _Notepad++_ is delightfully easy to use; just type you HTML text, save the file as _index.htm_ in say say the **x:\home\notes** folder, and it is instantly accessible from anywhere on the internet and any browser using the URL **https://myfamily.com/notes/**. (If it isn't then, most likely, your IIS website setting is not 'pointing to' the **x:\home** folder on your host machine. Or it could be something simple like your file name is _index.txt_ not _index.htm_. More generally, there are lots of such little 'gotchas')
* _Notepad++_ makes it easy to learn the basic syntax of HTML without having to learn all the intricacies of an IDE like VS Code; it is just you, the HTML code you typed in, and the _index.htm_ file.
* _Notepad++_ does not make it to find syntax mistakes you make; eg, you started a paragraph with the `<p>` but forgot to end it with `</p>`. Perhaps _VS Code_ can help address  
* _Notepad++_ does not make it easy to undo your changes, given that a newbie can and will make a lot of mistakes. In short, one definitely needs a version control system like _GitHub_, though it will <u>DEFINITELY</u> complicate the process, no matter how many people state otherwise! More on that later.

## _GitHub and Notepad++_
To be honest, I could not figure out how integrate _GitHub_ and _Notepad++_ 
* The problem is I have not internalized all the Git/GitHub jargon -- main, branch, fork, repository, pull, commit, push, etc. In world where I am still digesting all the jargon related to VPS, RDM, IIS, index.htm, HTML, CSS, JS, ... (the list is endless) having to learn all these new things is almost heartbreaking. At 70+ when it is difficult to remember what I had for breakfast yesterday, it is almost impossible to remember all these new terms.
* The solution may be a **one page cheat sheet** of mechanical steps.