## Notes

### Create Notes
* As a logged in user I want to be able to create new notes with a title and body text
	* When on any page by:
		* Clicking on the  `+ New`  button in the sidebar 
	* So that I can keep track of anything I may need to

### View Notes
* As a logged in user I want to be able to view my created notes
	* When on the `/notes` page view all of my notes by:
		* Navigating to the `/notes` page using the `Notes` button in the sidebar
	* When on the `/notebooks/:notebookId/notes` page view my notes in a specific notebook by:
		* Navigating to the `notebook notes` page by clicking on a specific notebook
	* So that I can view notes that I have previously created on a variety of topics

### Update/Edit Notes
* As a logged in user I want to be able to edit my previously created notes
	* When on the `/notes` page by:
		* Selecting a specific note to edit in the all notes list
		* Selecting the field I want to edit and saving the edit
	* So that I can make changes as my plans or thoughts evolve

### Deleting Notes
* As a logged in user I want to be able to delete my previously created notes
	* When on the `/notes` page by:
		* Selecting a specific note to delete in the all notes list
		* Clicking the `...` menu icon in the top right corner of the page
		* Selecting `Move to Trash` from the dropdown menu
	* So that I can remove notes that are no longer needed

## Notebooks

### Create Notebooks
* As a logged in user I want to be able to create new, titled notebooks to organize my notes
	* On the `/notebooks` page by:
		* Clicking the `+ New Notebook` button in the header/navbar of the notebooks section
	* So that I can create a place to organize my notes by category or purpose

### View Notebooks
* As a logged in user I want to be able to view a list of my created notebooks
	* On the `/notebooks` page by: 
		* Clicking the `Notebooks` button in the sidebar, which navigates me to `/notebooks`
	* So that I can see all of my created notebooks in one place and select the one that I may need at any given time 

### Update/Edit Notebooks
* As a logged in user I want to be able to edit notebooks
	* On the `/notebooks` page by:
		* Clicking the `...` menu icon in the right most column of a specific notebook
		* Selecting `Rename Notebook`
		* Entering a new notebook name in the subsequent modal
	* So that I can clarify the purpose of or just change the name of a notebook as my needs change or evolve 

### Delete Notebooks
* As a logged in user I want to be able to delete notebooks
	* When on the `/notebooks` page by:
		* Clicking the `...` menu icon in the right most column of a specific notebook
		* Selecting `Delete notebook` from the dropdown menu
		* Confirming that deleting a notebook will delete all associated notes and the action is irreversible
	* So that I can remove notebooks that are no longer needed