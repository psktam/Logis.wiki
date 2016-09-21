This space will discuss and describe the features that we want to have in the Logis project.

As mentioned on the home page, the core features of the Logis project are:

* **Centralized maintenance of logistics items:** Logis will need to host a variety of typical logistics items. The ones that we commonly end up using are:
	* Event planning documents
	* Rotations
	* Shopping/Loading Lists
	* Rides
	
Note: we do not necessarily have to treat all of these as separate items, and in fact, it may behoove us to merge many of these together. For example, event planning items ought to be able to generate shopping and loading lists that can then be assigned to people. 

* **Singleton Treatment of People and Tasks**: all people and tasks and various other items (vehicles, hardware, and other physical assets) must be treated as singleton objects. That way, changing one does not mean you must change a definition in another task somewhere else. 
	* Related to this, in implementing this feature, this allows us to easily generate summary reports for individual people, which will make the distribution of tasks much easier to understand.

Now, these are the extremely high-level features of the Logis project. We will now explain these features with more granularity in the following sections.

## Centralized Maintenance of Logistics Items
Logis needs to be the one-stop-shop for logistics specifications. Unfortunately, there are a large variety of logistics needs and tasks out there that we need to account for. Because of this, the underlying formulation of what a task should be needs to be carefully considered.

The current, most popular logistics needs are:
* Event planning
* Rotations
* Babysitting
* Shopping/loading lists

### Logistic Item Model
