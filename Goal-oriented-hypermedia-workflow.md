A system for which enables hypermedia clients to express a goal which the server directs them to achieve. This differs from traditional clients in which the server(s) generally do not have the context of what the client is trying to do.

Sample use cases

* Attending an event
* Purchasing a house

## Why Care? Why do we need this? What is different?

* Not top-down workflow
* Clients focus on the goal rather than the rel
* Additional workflows can be discovered as part of an existing workflow
* Allows work to be highly distributed across many systems
* Can model complex business processes across multiple vendors
* Does not require third party systems to be coordinated
* Can build on existing standards
* Client is in control

## How does it work? 

### Part I - Stating the initial goal
![](https://raw.githubusercontent.com/glennblock/2015-Greenville/master/images/Goal%20driven%20hypermedia%204.png)

1 - Client sends a context to a Context Controller to express the goal it wants to perform. The context contains the goal description and related data.
2 - Context Controller persists a Context resource. (add link here)
3 - Context is sent to the Workflow Controller.
4 - Workflow Controller validates that the Context contains the pre-requisite information.
5 - Workflow Controller returns an activity to the client
  * If the Context is valid, the controller returns an Activity containing a list of possible steps to the client, some of which are required and all off which may be performed in parallel. 
  * If the Context is not valid, the controller returns an Activity which contains steps for making the Context valid. 
  * Each step with the Activity has a reference to a task or workflow. It also contains a callback to the Context Controller to say that the step has completed.
  * There is a also a done callback to the Workflow Controller for when the Activity is completed
Each step completion callback request must contain a new nested Context with data from the completion of the step.
6 - The Context Controller persists the nested Context. 
* It then creates a new version of the current goal Context, which it updates with a link to the nested Context.
* Once the done callback is invoked, the Workflow Controller checks to see if the Activity has truly been completed (by looking at the goal Context) 
* If the Activity has not been completed, it will return a new Activity with the remaining steps that need to be completed. 
* If the activity has been completed, then it will return a new Activity containing the next of set of steps in the Workflow.

### Part II - Completing the activity and moving on
![](https://raw.githubusercontent.com/glennblock/2015-Greenville/master/images/Goal%20driven%20hypermedia%205.png)

## Whiteboard

![](https://raw.githubusercontent.com/restfest/2015-Greenville/master/images/Goal%20driven%20hypermedia%201.jpg)
![](https://raw.githubusercontent.com/restfest/2015-Greenville/master/images/Goal%20driven%20hypermedia%202.jpg)
![](https://raw.githubusercontent.com/restfest/2015-Greenville/master/images/Goal%20driven%20hypermedia%203.jpg)

## Candidate domain model

planning -> bookings
reconsiliation -> transitions

-Goal/State
  - need
    - preference
      - policy
    - requirement

planning:
  Advice
    potential-transition(state1, state2)
      option1
      option2
      option3

  rank(risk(needs), fulfill(needs)) = match(option1, needs)
  rank(risk(needs), fulfill(needs)) = match(option2, needs)
  rank(risk(needs), fulfill(needs)) = match(option1, needs)
  rank(risk(needs), fulfill(needs)) = match(option2, needs)

  plan
    booking1(option1)
    booking2(option2)

reconsiliation
  executed-transition(booking)


advice provider
ranker
planner
reconsiler