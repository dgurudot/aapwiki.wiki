### 1. Functional requirements
a. **Language translation**
- Language selection on installation & ability to change later too
- Show content as per language selected
- We implemented this functionality on website using Google translate API 

b. **Notifications**
- New Articles
- Extensible to Other Notifications like Video/Pic of the day etc

c. **Write new article via app not a priority**
- We can start with read only app

d. **Show all public content as shown on website**
- Categorisation of Content
- Categories can be shown like a horizontal scrollable list of Categories

Layout similar to Lead Stories/Trending section in inkl website would be great 
https://www.inkl.com/

e. **Recently Updated List of Articles**
- Top 5/10 list of recently updated

Layout similar to Lead Stories/Trending section in inkl website would be great 
https://www.inkl.com/


f. **Featured Lists of Articles**
- Our Must read/recommended content listed here

Layout similar to Lead Stories/Trending section in inkl website would be great 
https://www.inkl.com/

g. Simiarly to e & f, scope for more curated lists of articles should be possible

h. **Social media share buttons** on every page
- To allow readers to easily share articles

### 2. UI/UX

I feel Inkl app UI/UX is most apt for AAP Wiki 

Please do consider this if possible



### 3. PWA(Progressive Web-App) over Native app? 

a. Same playstore installation as Native app

b. can be updated from playstore to native app anyday if needed

c. Easier to build 

d. Will work across Android & iOS

e. Similar User experience as Native app

### 4. Wiki.js as PWA

https://js.wiki/feedback/p/progressive-web-app



## Psql DataBase details

### Table pages
                                      Table "public.pages"
      Column      |          Type          |                     Modifiers
------------------+------------------------+----------------------------------------------------
 id               | integer                | not null default nextval('pages_id_seq'::regclass)
 path             | character varying(255) | not null
 hash             | character varying(255) | not null
 title            | character varying(255) | not null
 description      | character varying(255) |
 isPrivate        | boolean                | not null default false
 isPublished      | boolean                | not null default false
 privateNS        | character varying(255) |
 publishStartDate | character varying(255) |
 publishEndDate   | character varying(255) |
 content          | text                   |
 render           | text                   |
 toc              | json                   |
 contentType      | character varying(255) | not null
 createdAt        | character varying(255) | not null
 updatedAt        | character varying(255) | not null
 editorKey        | character varying(255) |
 localeCode       | character varying(5)   |
 authorId         | integer                |
 creatorId        | integer                |
 extra            | json                   | not null default '{}'::json
 
 
