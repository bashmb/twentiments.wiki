**Twentiments integrates the Twitter and Indico Sentiment Analysis APIs to provide a unified platform for viewing the present and recent disposition of anybody who tweets.**

**User Features Include:**
* View mood of all registered friends at a glance
* Drill down to view a single friend's info including Twitter profile description and Tweet Text/Sentimement Analylsis Mood of last ten tweets.
* Compare two Friend's last ten tweets using a single chart

**Application Design Highlights:**
* Rails App that uses JS for several major front end features
* To avoid significant performance issues, Twentiments regulrarly queries the Indico and Twitter API's for tweet and user bio updates.  Users view a cached version of this data.  The database is updated using two Rakefiles that run automatically using Heroku's scheduler module.
* Comparison feature accessed using dynamic and static route (/:controller/:action/:user1/with_user/:user2)

**Other Notes**
* Appropriate Twitter linking in Ruby accomplished using twitter-text gem
* Appropriate Twitter linking in JS accomplished using jQuery Twitter Autolink library
* Front-end Framework:  Materialize CSS
* App hosting:  Heroku
* DB Engine: PostgreSQL
