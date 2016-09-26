# Architecture

If you're familiar with software patterns (and I am not), you will realize that Logis implements the [Model-View-Controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) software architecture pattern. Refer to the link if you need to know what it actually is, but it's rather straightforward. Let's lay out some of the basics, then, of what components of Logis belong to each component of the **MVC** pattern.

## Models

### Tasks
The basic unit of work in Logis will be called a **task**. A task is deemed to be an "atomic", that is, indivisible, unit of work to which you can assign a person/people and a due date. These are items such as "load trailer by 5PM on Saturday."

### Task Contexts
Now, tasks by themselves tell you what they ought to do, but they are rather meaningless without a context in which they are to be done. Great, you say to yourself, I know that I need to load the trailer by 5PM, but why do I need to load it, and are there other things that I need to do afterwards?

That's why **task contexts** exist. You can think of a task context as a collection of different tasks. This would be analogous to your What's Up Doc, or an Event Planning Doc. These documents not only show what tasks there are to be done, but it also shows how the tasks all fit together. 

For Logis, there are the following task contexts:

* Rotations
* Event planning
	* One-off events (ie: New Student welcome night, or a weekend trip)
	* Recurring events (SWS, ECM, Interhigh services)

### Users
In Logis, a **user** is a human being that is capable of performing a task. Until we begin acquiring androids to do the outreaching for us, I expect it will remain this way for a while to come.

Each user can be assigned multiple tasks, but no user should be assigned two or more tasks that conflict in time and/or location. That is because we humans, being of the world, literally cannot be in two places at once. Conversely, many users can be assigned to a single task, but again, no one user should be assigned to a task if it conflicts with assignments s/he already has. 

Additionally, it may be useful to treat users in groups or as variables. That's where **user groups** and **roles** come in. 

A **user group** is exactly what it sounds like: a group of users. These should be allowed to be hierarchical. That is, if you have a group like "4Corners", it would be useful to allow that to be broken up into subgroups like "4Corners/UCLA" and "4Corners/USC", and perhaps even further such as "4Corners/USC/Brothers", "4Corners/UCLA/Sisters". 

A **role** can be thought of as a nametag. Say that you assign someone to be original photographer for an event. Then, something comes up and you need to reassign someone else to be original photographer. You would simply change who the OP role is assigned to in this case.

This becomes useful when you assign a role to multiple tasks. By assigning a role, you can easily swap out and interchange people for different tasks.  

## Views
Now, how do we actually see the data that are embodied in tasks and task contexts? Why, we build views for them, of course, and I think this is what we've been needing all along.

As far as I can tell, there are two fundamental ways in which we view our logistics spreadsheets:

1. As planners
2. As peons

If you are a planner, you want a top-down view of all of the work that needs to be done. That's where things like the What's Up Doc are useful, because it tells the person who planned the event who is doing what at what time.

However, as a simple peon, (ie: the people who actually have to carry out the task), the spreadsheet format is poorly optimized for you. Unless you write a very robust spreadsheet parser, it's hard to see exactly *where* your name has been sprinkled in the massive What's Up Doc. Even worse is when your name is spread out among multiple documents in the labrynthine document workspace. And even worse than that is when the information on multiple tabs is inconsistent. 

We need a system that allows people to:

1. View tasks in a top-down fashion without having to fetch this data from multiple different spreadsheets and pages
2. Allow peons to view the tasks that they've been assigned to, again without having to hunt down the information across multiple spreadsheets and documents

That's why, for Logis, we define two views, creatively named the **planner view** and the **peon view**. From the discussion above, it is hopefully clear which is which.

### Planner View
The planner view interacts mostly with task contexts, and provides summaries of whatever task contexts the user wishes to look at. In this way, you can keep tabs on who's been assigned to what.