# WG Meeting Notes

### 4 October 2018

- Nonblocking collective operations should be a separate discussion and PR from other updates, since this is a significant semantic change

- Team alltoalls function should be added and alltoalls deprecated

- Portable types for collectives. For example, replace alltoall8/16/32/64 with types. Also, bitwise collectives are using types without standard binary representation. This can be a separate PR on top of existing proposal.

- Related to typing, since collectives are already slow, maybe adding datatype as argument makes more sense. With RMA, performance can be better with specific function per type.

- Examples for reduction operations mix C types and fixed width types. Fix these examples to be portable

### 11 October 2018

- Nonblocking collectives discussion resulted in large, open questions, such as progress model for NBI collectives, considerations for threading internal to implementations, and interaction with teams objects. The consensus was that nonblocking collectives will not be included in the upcoming teams proposal, and will be discussed for future versions of OpenSHMEM at a later time.

- There was some mention of the use of "split" for all team creation. Currently, "split" just means team create, even in the case of split_strided where some PEs in the parent team will end up in no new team.

- Team creation within threads may require more synchronization (e.g. barrier_all) than required for other collectives used within threads. Currently, the document states that split_* functions used inside of threads work just as do other collectives - a PE may not launch more than one collective on a team at a time. The question is whether it should be supported to simultaneously split two different teams in two different threads, or whether all team creation calls should be serialized and ordered by the user to protect global team creation resources.

- Team creation with currently requires that all PEs in the parent team perform a barrier between splits of the parent team if the resultant teams will have some overlap. This brings up a few issues.
  - Can implementations support splitting teams with the NOCOLLECTIVE option into new teams as currently specified? 
  - If teams contain resources specific to splitting, should there be a NOSPLIT option to avoid overheads?
  - Should there be a new API call similar to a barrier but that is only used between team creation events so that implementations without need of barriers in this case can implement it as a no-op?

- In general, these issues seem to be converging. A pdf of the current proposal should begin to circulate next week to get more input and finalize some of these choices.
