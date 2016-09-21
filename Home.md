# Purpose
This is the design documentation of the Logis project, which is my attempt to overhaul the way we do logistics at our church because, frankly, I don't like it.

# What and Why?

At our church, our logistics are essentially driven by Google docs. Namely, by tons of spreadsheets on Google drive. I think we do things this way because of the following main reasons:

1. **Flexibility**: since spreadsheets only enforce that you have tabular data, it's easy to whip up a new one without having to think too hard about it. 
2. **Easily Accessible/Widely Available**: Having them on Google drive means that new information can be quickly disseminated to the rest of the team. Additionally, having them on Google drive means there is a (somewhat) centralized location for all of the information you need to know
3. **Automated Rendering/Editing**: Lots of pretty formatting options allow you to make your logistics documents "easy to read", and formulas allow you to reduce the number of lines you have to change when you want to reassign someone or change a task.

There are, however, many problems with this, that I see, and some actually arise from the so-called "strengths" of spreadsheets:

1. **Too much flexibility:** The flexibility afforded by spreadsheets means that people inevitably end up abusing its free-form nature, creating many custom formats that make sense to one person, but not to the general population who has to constantly change gears in order to parse the document.
2. **Information Hoarding:** The What's Up doc constantly morphs into a big, bloated god-object-like document that contains details about everything, and buries redundant information in an ever-growing array of tabs. Periodically, this is cut down to size, but until then, it becomes more ambiguous as to what information is relevant and what isn't.
3. **Redundant/Inconsistent Information:** This is somewhat mentioned in point 2, but deserves its own point as well. Since large docs are hard to parse and contain lots of information, what I've seen happen is that people like to create "summary pages" for the large, info-heavy docs. The problem with this, however, is that it's just too easy to not relate the information on the summary pages to the pages they are based on. Because of this, as further edits are made to the main document, those changes then have to be re-made on the summary doc, which is extra work and is inherently unreliable because after all, these are humans making these changes. 
4. **Decentralized Responsibilities**: Since information can often be spread among multiple documents: rotations, What's up Doc, custom planning docs, etc., it's hard to figure out exactly what you're supposed to be doing any given week without rifling through multiple different, scattered documents without a clear hierarchy. 

## The Solution
Logis will attempt to solve the problems enumerated above, while trying to retain as many of the advantages of spreadsheets as possible. The idea is to be able to retain the ability to edit and maintain multiple kinds of logistics documents, while at the same time, be able to generate a single, consistent summary of all of the tasks assigned to any one person. That way, you don't have to scramble around to find out what your responsibilities are, nor do you have to edit five different spreadsheets to effect one change.

The core features, therefore, can be described as follows:

* **Centralized Logistics Management**: Just as Google docs allows you to maintain all of your logistics in a central location, Logis will attempt to do the same. We will need to host a variety of different tasks in order to support this:
	* Rotations
	* Shopping lists
	* Loading lists
	* Event planning
* **Singleton Treatment of People and Tasks**: By treating people and tasks as singletons, it allows changes made to one to propagate to all other places where it is mentioned. That way, you don't have to edit five different spreadsheets when you just want to change one detail. It also allows you to easily generate summary reports for individual people! 