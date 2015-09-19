A system which allows clients to express a goal and the server helps them to achieve it. This differs from traditional clients in which the server(s) generally do not have the context of what the client is trying to do.

Sample use cases

* Attending an event
* Purchasing a house

# candidate domain model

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