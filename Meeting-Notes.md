# WG Meeting Notes

[Teams WG 2018-10-04](Teams-WG-2018-10-04)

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

### 18 October 2018

- There was general approval for the concept of deprecating barrier/barrier_all and not providing any team barrier due to the problem of quieting multiple contexts per team. Barrier is replaced with quiet followed by sync.

- There are instances of the use of "collective" as a noun. This should be replaced with "collective operation", since collective is only an adjective.

- The general point was raised that we are introducing error code conventions. The PRs all state that collective operations return nonzero if SHMEM_TEAM_NULL is passed but behavior is undefined for other cases of invalid team pointers.
   - Behavior should not be undefined in one case but defined as error in another. This seems arbitrary.
   - In the rest of the spec, there are a couple of cases of return nonzero for error, but not enough to necessarily say that this is how this should be for all routines.
   - Returning some newly defined type like shmem_err_t introduces complexity to library writers for no currently justified reason
   - Consensus: Have an int return type for all new collective routines so errors can be defined later or by implementation. Make behavior undefined for any team argument that would not allow collective op to complete.

- Are teams destroyed in shmem_finalize()?
   - This is not currently specified anywhere
   - What happens when a team is destroyed and its contexts still exist?
   - What happens when all contexts for a team are destroyed? Does this trigger some destruction of the team internally?
   - Discussion on this point will continue in the next call.

### 25 October 2018

- Error codes for collectives
   - Based on previous discussion, the PRs were updated to include integer return code with undefined behavior. In other words, implementations can do as they wish for return code meanings
   - The point was raised that having a "zero for success, nonzero for error" would be fairly loose definition but that would guarantee portable error checking and prevent implementation divergence.
   - Problem: What is success for a collective? Local success means the calling PE could get back zero but other PE could get back nonzero. Global success means if one PE gets back zero they all do.
   - Example of problem: If the root PE in a broadcast gets back zero does that mean all the other PE got the value?
   - More community input is needed to resolve this question

- Team destruction
   - What does team destruction mean? General consensus is that after a PE returns from a call to the team destroy routine, all resources assigned to the team will be free to be re-used.
   - When a team is created with option for N contexts, it will have enough network resources to create those contexts. When it is destroyed, those resources need to be released. However, private contexts created from a team cannot be destroyed automatically in team destroy routine since they belong to other threads.
   - When team heaps are added, team destruction will make the heap unavailable, so any items malloc'd on the heap will be lost.
   - Consensus: It is up to the program to destroy any contexts created from a team before called the routine to destroy the team. In general, it will be up to the program to free any resources dependent on the team before the team is destroyed
   - Still open question: What is the implementation responsible for doing to alert or throw errors if a team is destroyed and some resources cannot be released?

### 8 November 2018

- Error detection and what the spec can promise
  - Problem with sentence in collectives intro: "Return value indicating success in a routine cannot guarantee all future actions"
  - This is very generic. Really all system libraries are like this, so why say it here?
  - Consensus: Remove this statement

- Network Reliability and Error detection:
  - The former model for OpenSHMEM provides a reliable network, so there are no error codes or need to deal with problems at the application level. That responsibility is on the system. 
  - In the current model we are trying to create with team creation, the network may fail to provide some resource or some other thing may go wrong and the application can detect it.
  - Can we mix these models? What is the right way to do this?
  - No particular consensus but general attitude is that it is possible to mix these models if this is the way we are going

- Failure modes
  - Most long running apps will checkpoint
  - Recoverable errors, e.g. resource allocation failure, will allow an application to keep on running at some reduced level of resources
  - Unrecoverable errors means something in the library or system will not work right anymore after this, so reboot from a checkpoint
  - Could be detected with something like `return_code || SHMEM_ERROR_FATAL`
  - Consensus: Good ideas but too much to add in this proposal.

- SHMEM_DEBUG
  - Should this environment variable have some effect on error checking or error handling?
  - The problem is that enabling debugging checks may mask failures. So, if error detection is coupled with debug checks, this creates a problem in trying to diagnose errors.
  - Consensus: debugging checks and error handling are orthogonal to each other

- Configuration in/out
  - What good are these configuration out values? If the system passes out some value from a team create, it isn't any kind of promise, so why give it back to the programmer? They will keep trying the config and it keeps failing
  - Creating teams without collective support becomes a collective operation if I request some global limit on the out value of the config
  - No final consensus but leaning in the direction of removing the out value of params
