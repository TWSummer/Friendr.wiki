# Functional Component Hierarchy

* Root
  * App
    * Nav Bar
    * Main Page
    * Footer

## Nav Bar
* Components
  * `NavLinksContainer` + `NavLinks`
    * State: `Session`

Note: All other components are rendered inside of `MainPage`

## Profile
* `Profile Container` + `Profile`
  * Route: /#/profile/:username
  * State: `profiles[:username]`
  * Components:
    * `ProfileHeader`
    * `ProfileBody`
      * `ProfileBodyItem`
        * Needs ability to edit text
    * `ProfileAside`

## Search 


* Browse Matches
  * Search Criteria
    * Age Range
    * Distance
    * Others...
  * Sort By (Match %)
  * Results
    * User (many of these; 3 per row)
      * Profile picture
      * Name
      * Age
      * Location
      * Match %

* Profile
  * Head
  * User Essays
  * Basic Details
  * Match Questions

* Match Question
  * Head
    * Back to Profile Link
  * Main
    * Friend Questions Header
    * Question Box
      * Question Text
      * My Choice Options
      * My Ideal Friend's Answer Checkboxes
      * Importance Selector
      * Explanation Textbox
      * Answer or skip buttons
  * Right Aside
    * Highest Match Possible
    * Total Questions Answered

* Messages
  * Header
  * Message List
    * Message List Items (Many of these)
      * Friend's Picture
      * Friend's Name
      * Message Glimpse
      * Timestamp