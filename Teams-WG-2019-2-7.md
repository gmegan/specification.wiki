Discussion for this meeting was around the usefulness and usability of NO_COLLECTIVE teams

- NO COLLECTIVE teams cannot create contexts
  - Generally, the usefulness of teams without collectives is to optimize point to point
  - Currently contexts are the way to manage point to point and atomics
  - Context creation may or may not be collective based on underlying network
  - In some cases we may be able to make context over team without collectives, depends

- Collectives teams cannot be made from teams without collectives
  - Point was brought up that NO COLLECTIVES seems to imply no communication, but why?
  - There is meant to be some way to make teams quickly and locally, and NO COLLECTIVES was made for that reason
  - From a semantic perspective, this is broader than just NO COLLECTIVES. It is really a different type of thing, which in turn has a bunch of limitations more than just having no collectives
  - Technically, team split is a collective operation on the parent, so semantically it does track that teams without collectives cannot split, but in the API, the rules for team split are somewhat different than the other collective operations on a team.