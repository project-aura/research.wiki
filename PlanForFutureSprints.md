# Plan for future Sprints

- [Plan for future Sprints](#plan-for-future-sprints)
  - [Our Approach](#our-approach)
    - [So far we have](#so-far-we-have)
    - [What we need to focus our efforts on](#what-we-need-to-focus-our-efforts-on)
  - [Sprint Breakdown](#sprint-breakdown)
    - [Sprint 1](#sprint-1)
    - [Sprint 2 (Current)](#sprint-2-current)
    - [Sprint 3](#sprint-3)
      - [What to complete](#what-to-complete)
      - [Tasks](#tasks)
    - [Sprint 4 & 5](#sprint-4--5)
      - [What to complete](#what-to-complete-1)
      - [Tasks](#tasks-1)
    - [Sprint 6](#sprint-6)
      - [What to complete](#what-to-complete-2)
      - [Tasks](#tasks-2)
    - [Last Sprint](#last-sprint)
      - [What to complete](#what-to-complete-3)
      - [Tasks](#tasks-3)
  - [Details](#details)
    - [Regarding](#regarding)

## Our Approach

Provide users in Los Angeles with a database of coffee shops, tea/boba houses, and breweries that are catered towards our users preferences.

### So far we have

- Created a marketing page
  - Includes a contact page
- Created an App page
  - Calls user to action
  - Shows how the app reacts to input
- In server
  - Database
    - Pre-Seeded Data
  - API
    - One endpoint for getting all business locations

### What we need to focus our efforts on

- Creating Aura database
  - Includes coffee shops, tea/boba houses, and breweries in Los Angeles
  - Provides info
    - Already known info from APIs (Google,Yelp, etc.)
      - Is this even legal??
      - If they change there data, how do we adapt?
    - We need to create our own information
      - Auras
- Continue developing UI
  - Picture background behind user input
  - Responsive design
  - Cards display information when we click them
    - For additional info, link to Yelp/Google
- Continue developing Server-Side
  - Database
  - Enhance search engine algorithms (SEO)
    - Filtering
    - Relevant Displays
    - Counter for # of times visited
    - Save users past experiences to help SEO

## Sprint Breakdown

### Sprint 1

- Create Marketing Page
  - Create Contact Page
- Create App Page
- Create Seed Data
- Develop Backend

### Sprint 2 (Current)

- Merge App and Marketing Page
- Continue developing backend
  - Able to access data
- ReDefine Scale
  - Focus on LA shops

### Sprint 3

#### What to complete

- App works on React
  - Clean up Code
- Add More to our database

#### Tasks

- Continue Developing Database
  - 8 Locations per Aura
  - Add Aura and Image for Locations

### Sprint 4 & 5

#### What to complete

- Finish React Conversion (Sprint 4 Thursday)
- Add images to database (Sprint 4 Thursday)

- Have search work
- App Page Responsiveness
- Pop up card
  #####Maybe
- Advanced Search

#### Tasks

- I can search
  - First only according to Aura
  - Default values
  - Then by Activity
  - Then GoodForGroups
- I can search according to Aura, GroupSize, and Activity
- Handle Search
  - Only based off of Aura (At least)
  - 10 locations pop up per search
- Update Database
  - Add Activity and GoodForGroups to Locations
- Update Handle Search
  - Prioritize places that match more with your results
  - Define how you're prioritizing.

### Sprint 6

#### What to complete

- App Page Fine Tuning
  - Make Responsive
  - Have Search Results Banner Reflect Styles
  - Fix Header
- Create search algorithm
- Details pop up when you click the card
  - Details include link to yelp
- I can search
  - First only according to Aura
  - Default values
  - Then by Activity
  - Then GoodForGroups
- I can search according to Aura, GroupSize, and Activity

#### Tasks

- Add Pop Up Cards

### Last Sprint

#### What to complete

#### Tasks

## Details

### Regarding

- Creating Aura database
  - Provides info
    - Already known info from APIs (Google,Yelp, etc.)
      - Is this even legal??
      - If they change there data, how do we adapt?

Instead of storing their data, we store the business IDs. When Client requests our server, we make a call to API (Yelp/Google) with the ID. We can then append our own data.
