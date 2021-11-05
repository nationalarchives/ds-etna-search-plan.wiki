These are the weeknotes for the Search Beta, part of the Etna Public Beta project. Each week we'll round up the team's activities and discuss issues that we encounter.

## What is Search Beta?
The Search Beta aims to build, in 4 months, an MVP of a new search service that will eventually replace the Discovery and TNA website search.  Search Beta must enable users to do the following:

* Search the TNA catalogue
* Search other archives records
* Search website content and media.

As well as greatly improving upon the presentation of search results, filters, help and guidance and general user experience. At the same time we're being realistic about what is achievable in the time allocated to this project. Search is vital to uncovering records within our catalogue and we want to ensure all users can find what they want and how to access it quickly and easily. We also want to preserve the current features of Discovery that work well but, wherever possible, we want to improve upon those too.

To help us deliver the Search Beta we've once again partnered with [Numiko](https://numiko.com/) and [K-Int](https://www.k-int.com/). They'll be working with us over the next 4 months.

## What we've been doing so far

* Last week we held a technical scoping session. The intention of this workshop was to quickly gauge features the team broadly agreed would be possible in the 4 month Search Beta timebox. We used the [MoSCoW](https://www.productplan.com/glossary/moscow-prioritization/#:~:text=MoSCoW%20prioritization%2C%20also%20known%20as%20the%20MoSCoW%20method,initiatives%3A%20must-haves%2C%20should-haves%2C%20could-haves%2C%20and%20will%20not%20have.) prioritisation approach to group features in a quadrant of 'Must have', 'Could have', 'Should have' and 'Would have' (if we have the time). While not a perfect science MoSCoW does allow us to get a quick survey of what the team believes is doable, given the time and resources.
* This week our focus has been on user research, in particular reviewing the known pain points around Discovery search. Identifying the day-to-day issues our users encounter is key to finding effective solutions. These issues are then combined with goals, business needs and other requirements to build a set of user needs that we can use as a point of reference for the forthcoming work. As well all Etna activities, the starting point is our [Alpha goals](https://github.com/nationalarchives/ds-alpha/wiki/Project-Alpha-Goals), which remain our ultimate guide for the project.
* We discussed switching from Elasticsearch to [OpenSearch](https://aws.amazon.com/opensearch-service/the-elk-stack/what-is-opensearch/), Amazon's new service based on Elasticsearch 7.10.2 and Kibana 7.10.2. The team has discussed at length the pros and cons of both technologies, which are largely identical at this point in time. We believe OpenSearch is the best fit for our MVP, but we will review this in March '22 to ensure this remains the right choice.
* Discussions have also begun into how we introduce incremental updates to the data we're using for Etna and Search. We want Search results to be up to date and comparable with Discovery's results, so this is a step toward that outcome.
* The technical team has also begun planning how we will migrate the Etna services from their temporary location on platform.sh to AWS in preparation for the increased computational needs of Search and usage that a Public Beta service will bring. These are early days but we're already building the foundations of a robust platform for our users.


## What we're doing next week
* Works gets properly underway next week with the first sprint, Sprint 0, which starts on Tuesday with a planning session. Once again we've formed a multidisciplinary team, called the Finding team, to build the MVP. Most of the team worked on the Private Beta (and Alpha before it), but we're also welcoming a few new faces to help us through the next few months.
* The goals of this sprint are to define the user journey through the Etna Search experience and where they intersect with the other [Beta services](https://beta.nationalarchives.gov.uk/)(login required). This will also allow us to identify all the screens and interactions that we'll need to wireframe and test in coming weeks. Our aim is to complete all UX and design work before Christmas so that development can begin in the New Year.
* We'll also be involving stakeholder and subject matter experts from Archive Sector Development, Cataloguing and CEE in this process, so we can be confident we're capturing the needs of our business users too.
 
## Don't forget

* If you would like us to talk about the Search Beta (or Etna) with your team, please get in contact with either Ruth Roberts, Maria Cieslak or Simon Wilkes so we can organise a call.
