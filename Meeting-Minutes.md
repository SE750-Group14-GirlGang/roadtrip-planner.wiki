## Meeting 2021-03-30
**Time** 3:30pm  
**Attendees** All present

### Agenda
* Come up with some basic design ideas together
### Minutes
* Used Google Slides for design
* Made Design for MVP application
### Action Points
* Laura to finalise colour scheme and show examples of its usage
* Denise to do map page design
* Courtney to do packing list page
* Jenna to do itinerary page

## Meeting 2021-04-06
**Time** 5pm  
**Attendees** All present

### Agenda
* Discuss designs
* Describe user flow through application
* Create and assign issues for this sprint

### Minutes
* Decided that each page will have the following states
    * IS owner and information HAS NOT been set up yet
        * No information state with an option to add the information
    * IS NOT owner and information HAS NOT been set up yet
        * No information state
    * Information HAS been set up
        * Information state
* It is a stretch goal to implement changing information after it has been added, so we will not yet cater for this

### Action Points
* Denise to set up mongo db and create a database schema
* Jenna to investigate auth0 and set up the login page
* Laura to initialise create-react-app
* Laura and Courtney to work on frontend shell (header, sidebar, routes)

## Meeting 2021-04-13
**Time** 11am  
**Attendees** All present

### Agenda
* Revise work down
* Create issues for next sprint

### Minutes
Standup:
* Courtney
    * Topbar
        * Works with the dashboard
        * Not sure if it works with the main pages
        * Will create PR soon

* Denise
    * Merged in api endpoints 
    * Needs to do testing
    * Would like to do more advanced endpoints for packeditems
    * Need to talk about the user database

* Jenna
    * Setup the Auth0 authentication
    * Need to investigate issues with routing (related to work with Flynn)

* Flynn
    * Has set up sidebar
    * Has started creating routing between pages

Rest of meeting spent peer-programming on the application

## Meeting 2021-04-17
**Time** 3pm  
**Attendees** All present

### Agenda
* Make issues for next sprint
* Assign issues
* Discuss Assignment 2 video
    * Content we have written
    * Slides
    * Plan for filing
* Add Eslint and Prettier to our application

### Minutes
* Spotify - issue where you are only able to give Spotify a specific like to redirect back to :(
    * Ideas: useHistory(), give it a URL that matches a route that will check your history then send you back to the 





