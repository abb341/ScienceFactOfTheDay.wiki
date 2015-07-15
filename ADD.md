##Objective
Science fact of the day is an app that gives users a new scientific fact every day.

##Audience
This app is targeting kids who have not taken a serious science course before, but are interested in the field.

##Technical
###External Services
Parse API, Realm API, Facebook API

###Screens
FOTD Screen: Start at the fact of the day screen. This screen displays the fact of the day and allows the user to share the fact with friends. At the end of the fact, a source will be listed. The user can click the link of the source so that they can learn more about the topic. In the top left corner of this screen is a pop up menu that allows the user to navigate to other Screens.
FOTW Screen: The facts of the week screen can be accessed via the drop down menu. This screen shows a tableview of the 7 facts from the past week. The user can see these and share them with friends as well.
Info Screen: Tells user why science is important, share and rate the app, lets the user contact the developer with any complaints or suggestions. Also gives credit to sources where I get my icons.

###Views/ViewControllers/Classes
Views: WebView, TableView
View Controllers: FactOfTheDayViewController, FactsOfTheWeekViewController, InfoViewController
Classes: ParseHelper, Fact, OldFactTableViewCell

###Data Models:
Fact: forDate (number), contentOfFact (String), Source (String), Source Url (String)

##Experience
User wakes up in the morning and receives a notification that gives them a new fact of the day. They open the app to read more and share with friends.
Similar Apps: SAT QOTD

##MVP Milestones
Week 4:
-Fix so that Facts can be multiple lines - **Done**
-Create a fail safe so that if I make a typo on Parse, there will still be a fact of the day i.e. create a default fotd and make sure the app won't crash if there is no fotd on parse or if there are more than one fotds on parse
-clean up code
-add 10 fotds onto parse
-work on logo design
-create pop up menu that allows user to navigate between screens - **Done**

Week 5:
-Work with realm to store recent fotds onto phone
-User should be able to open up the facts of the week screen and see facts from the past 7 days
-add 10 more fotds to parse
-work on graphics designs
-add an error handler

Week 6:
-Add a settings button to the info screen
-add push notifications that notify the user at 8 am that there is a new fact
-user can toggle push notifications in the settings screen
-Work on graphics designs

Week 7:
-Make sources available to user
-Put sources and urls on parse as Strings
-User should be able to click the link and see a webview
-Work on graphics designs

Week 8:
-Work on graphics designs
-Fix remaining memory issues
-Publish to app store