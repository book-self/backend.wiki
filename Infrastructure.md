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
    * We can focus on building the app
    * Most "real world", if we want that experience
  * Cons
    * Most expensive after taking advantage of free tiers
* Cloud bare infrastructure (Everything hosted on a virtual server on AWS/GCP/Azure/Digital Ocean/etc.)
  * Pros
    * Cheaper option once free tier is depleted, if keeping it running long term
  * Cons
    * Manual setup
* App stack Huroku
  * Pros
    * Easy
  * Cons
    * Free tier limited to 512MB RAM per container - probably not enough for Java app with a recommendation engine
* ???

# Other Thoughts
* Monitoring infrastructure can be spun up for class and then killed after we're done, saving on costs