# Meeting #3 Details
Date: Tuesday 17 March  
Location: 303-155    
Time Started: 12:06pm  
Time Ended: 12:23pm  
Members Absent: Thomas and Andrei  

## Minutes
Status update:
 - Grun Wua is almost ready to push delete method  
 - Kazuki has update post ready  
 - PRs for those coming soon - issues to be created  
 - Post detail page is close to finishing (may or may not be finished for demo)   
 - Joseph needs to do the styling model  
 - CI/CD deployed. There is a page on the wiki called DevOps  
 - Need to create an issue for connecting backend and deployment/Issue may have been approved  
 - NPM proxy issue needs one more approval  
 - We need to come up with a list of tasks needing to be done for demo and discuss what we will do in the demo    
 - No code on master for backend yet - hopefully by end of day today  
 - Cant test calls are being made since backend code isnt up   
 - Create issue to update endpoints - keep /api  
 - Documentation is basically done. Everyone to review and edit on Thursday  
 - Only 2 or 3 people max for demo - should discuss this tomorrow (Timo and Josh K)    

To Do:   
 - Backend get everything done by this arvo so frontend can hook it up  
 - Post detail page needs to be done. If help required then ask.  

--------------------------------------------------------------------------------------------------------------------------

# Meeting #2 Details
Date: Wednesday 11 March   
Location: 405-662A  
Time Started: 12:11pm  
Time Ended: 1:06pm  
Members Absent: Joseph, Rodger, Angela, Tyger, Andrew, James  

## Minutes
 * We have a basic set-up but need to decide features
 * James working on UI but he is absent
 * Teams
    * API
    * Integration (link with API)
    * Frontend
 *  MongoDB recommended because it is widely supported as compared to SQL
 * Add, get and delete posts functionality

  
Workflow:  
 * From user POV:  
     * Login (feature for later, anon for the time being)  
     * Front-page which has existing posts (API for fetching existing posts) ---- /posts  
     * Specific posts - detailed view (API); post text and comments displayed ---- /posts/(id)  
         * ability to create a comment (create body) ---- /post/(id)/comments  
     * Create a post (API) - title, body, id assignment as it is not in DB     

 
Task Allocation:  
Everyone needs to be writing unit tests for their code. Testing done using 'Jest'
 * Backend (4 to 5 people): Andrew, Grun Wua, Kazuki, Thomas, Tyger, Rodger
     * Marshalling API calls to DB
 * Frontend 
     * Page-by-page approach
         * Front Page (2 to 3 people): Clayton & Josh K & Andrei & Angela
         * Create Post Page (2 to 3 people): Ernest, Gavin & Allen
         * Post Detail Page (2 to 3 people):  Frank, William, Joseph
         * Overarching concerns ie look and feel (2 to 3 people): James, Timo
 * DevOps
     * CI/CD (2 people): Tia & Samantha 
     * (Code standards)
     * Deployment
 * Documentation (1 to 2 people): Parie & Josh F
     * Issue template
     * Creating processes
     * Manage the Wiki
     * Code standards
     * ReadMe  

  
Other Details/Tasks:
 * Detailed API spec (due Friday 13th March) - Backend Team
     * Should go onto Wiki
 * Backend API implementation
 * Frontend API consumption
 * UI implemented using mock data (due Saturday 14th March) - By Frontend team
     * Issue per page
 * AirBnB style guide to be used
 * License:
     * MIT
 * Code of Conduct:
     * Wiki Team to create
  
--------------------------------------------------------------------------------------------------------------------------  
  
# Meeting #1 Details
Date: Monday 9 March
Loaction: 405-662A  
Time Started: 4pm  
Time Ended: 5:04pm  
Members Absent: Allen, Kazuki  

## Minutes
  * Make sure you are on the GitHub repo (Ask Timo for invite if you haven't already)  
 
Project
  * Has to be something that the next group who picks up the project can play with
  * Web-App
    * ReactJS + node.js
* Potential ideas:
    * Straw poll but better -Timo
    * Online code editor - Andrew
    * Text decryption/encryption
        * ~9 simple algorithms
        * Easy for 20 people to work on
    * App that allocates part 4 projects - Ernest
    * Slack clone
        * Easy to split up work
            * Different components
        * COMPSYS people have experience with backend side
    * Reddit clone
 
Issues to create
* Boilerplate (structure)  of the project
    * For both frontend and backend
* Features
    * Upvoting
    * Downvoting
    * Tree structure (similar to reddit)
    * Authentication 
    * Anonymity
    * Profile
    * Sharing content
    * Uploading attachments
    * downloading attachments
    * Reddit permalinks
    * Share to other platforms
    * Database
        * Set up SQL database
        * Use an orm (lets you access database without worry about the type of database)
    * Format in markdown
    * Post pictures
    * Subreddits
        * Including private
    * Monetization
        * Payment portal
        * Buy new fonts etc
            * Can also use karma to buy
    * Reddit gold-esque 
 
Roles we need
* Backend
* Frontend
* Documentation