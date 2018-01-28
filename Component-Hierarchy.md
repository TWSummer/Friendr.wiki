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
  * Route: `/#/profile/:username`
  * State: `profiles[:username]`
  * Components:
    * `ProfileHeader`
    * `ProfileBody`
      * `ProfileBodyItem`
        * Needs ability to edit text
    * `ProfileAside`

## Search 

* `SearchContainer` + `Search`
  * Route: `/#/search`
  * State: `search`
  * Components: 
    * `SearchResultItem`

## Questions

* `QuestionContainer` + `Question`
  * Route: `/#/questions`
  * State: `questions` + `question_options`

## Messages
* `MessageIndexContainer` + `MessageIndex`
  * Route: `/#/messages`
  * State: `messages`

* Messages
  * Header
  * Message List
    * Message List Items (Many of these)
      * Friend's Picture
      * Friend's Name
      * Message Glimpse
      * Timestamp