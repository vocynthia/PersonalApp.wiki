# My App Name
A music app that streams music posts from tumblr it is similar to turntbl and http://www.egoisticalgoat.de/ except it is made for ios and can play in the background or when the phone is turned off and can continuously stream. 
## Audience
Anyone who goes on tumblr or listens to music blogs from tumblr or run their own. Majority of tumblr users are teenagers but the blogs are public and all ages can enter music blogs.
​
## Experience
A user opens the app... [complete this thought]

## MVP
- enter a username from tumblr and the app will only stream audio posts from that blog
- MUSIC CAN BE PLAYED IN THE BG AND WHEN PHONE IS OFF AND **AUTOMATICALLY MOVE ON TO NEXT SONG AFTER FIRST SONG IS OVER**
- music player (pause/play/scrubber/ go back and go forward otherwise known as skip function or go back function or restart song function)

## Extra Features
- shuffle 
- tag bar is important for people who don't have a music blog but have a music tag or different genres
- repeat song
- playlist
- search function
- volume

 
# Technical
## Models
- tumblr posts

​
## Views

[paper prototype](https://files.slack.com/files-pri/TACEY3Z4Y-FBWB32HD0/image_from_ios.jpg)

## Controllers
[What controllers will we need? What will they do?]
​
## Other

**OAuth Consumer Key:**
7uLhMXjYCmqyvzkaWqCXiSZ3RTEIEh9ex8QR3AWAY5RdpGXKcU

**Secret Key:**  
lbcXyvi7qj5FX7jRPcPdJ9WrGAeuFDmyncC4EbNzPnsw46TSbU


**base url:**

api.tumblr.com/v2/blog/{blog-identifier}/posts[/type]?api_key={key}&[optional-params=]

- api.tumblr.com/v2/blog/ = base


**replace:**

- blog-identifier = url of blog

- [/type] = what type of posts (audio)

- {key} = oAuth Consumer key
​
# Weekly Milestone
## sugestions
- main screen is confusing. it looks like a login screen or as if you have to put your own personal username not just anybodys regardless you have a tumblr or not
- hard to read
- scrubber looks like a volume maybe remove it
-label that explains what app does
## tasks
1) UI  👍 
2) learn how to authenticate and get access to the API 👍  
3) get posts 👍 
- get the value from the text field 👍 
- add the value to my base url 👍 
- use the url to make a network request 👍 
- front end making a request to tumblr's API 👍 
4) filter posts to be type audio👍 
5) for each audio post get the meaningful data (parson JSON) 👍 
- Tumblr will return the audio 
6) learn to play each audio track 
7) display (tableview) 👍 

uhhh
- if there are no audio posts but username is valid, will be segued to next page but will be shown with (no results)
* make it so it will still segued regardless if username is correct or not but (no results) pop up
 - OR will only segue if username is valid. if username is invalid then a label will pop up and say (invalid username!!)

## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- find for API tumblr music posts
- better design document and make basic UI 
- tableview that is infinity scroll
- look at other music apps for more references 
- make sure i can receive json data by using an example username (mine!!)
- find how to filter thru the data to return the audio file,artists,title,album art,album
- put that info in tableview
- connect username filling into text field etc etc will only segued if correct  etc etc
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- workable music player
- task 2
- task 3
- [...]
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1
- task 2
- task 3
- [...]