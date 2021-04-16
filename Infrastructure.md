# Requirements
* Free or really cheap
* Ability to run Java backend
* Ability to serve React app (i.e., static site hosting)
* Postgres or similar DB
* Integration with GitHub Actions
* Built in infra monitoring

# Nice to haves
* Built in app monitoring and log aggregation
* Built in, or easy integration with, authentication provider
* Object storage for thumbnails -- possibly could be used to serve static website files
* Provider managed SSL

# Provider Options
* Cloud managed infrastructure (VM (Java), S3 (React app and thumbnail storage), RDS, VPC networking)
  * Pros
    * Most "real world" if we want to experience being cloud-native 
    * Built-in monitoring (CloudTrail, et al)
  * Cons
    * Most expensive after taking advantage of free tiers
    * Higher learning curve than something like Heroku
* Cloud bare infrastructure (Everything hosted on a virtual server on AWS/GCP/Azure/Digital Ocean/etc.)
  * Pros
    * Cheaper option once free tier is depleted, if keeping it running long term
  * Cons
    * Manual setup
    * Highest learning curve for those that aren't familiar with linux administration
* App stack on something like Huroku
  * Pros
    * Easy
    * Tons of plugins including custom app metrics, dashboards, authentication
  * Cons
    * Free tier limited to 512MB RAM per container
      * Probably not enough for RESTful Java app with a recommendation engine
      * Might get around this by splitting recommendation engine int own VM... but still would be pushing it
    * DB limited to 10k rows (should be plenty for class tho...)
* ???

# Other Thoughts
* Monitoring infrastructure can be spun up for class and then killed after we're done, saving on costs