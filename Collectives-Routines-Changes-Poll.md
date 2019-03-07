This page describes the polls to determine changes to the collective routines for OpenSHMEM Teams

the original description of the issue is here: https://github.com/gmegan/specification/pull/84

### Poll 1: 8/16 bit collectives in addition to 32/64 bit

https://doodle.com/poll/6dretrharavuz54y

This poll is regarding the addition of 8 or 16 bit versions of all collectives which currently support untyped 32/64 bit versions.

The options include whether to add both 8 and 16 bit versions, just 8 but versions, or no addition. Another question is whether to call the 8 bit version "8" or "mem", as in:

    shmem_team_broadcast8

OR

    shmem_team_broadcast_mem
    

### Poll 2: Reductions

https://doodle.com/poll/4v8759ia4hw4fn7y

There are 4 options on this poll, which are the four combinations of the following options:

1. Provide (A) type-generic and typed interfaces or (B) only type-generic interfaces
2. Provide (A) operation-named reductions or (B) operation-as-argument reductions

1A + 2A

    void shmem_team_OP_to_all(shmem_team_t team, TYPE *dst, const TYPE *src, size_t nreduce);
    void shmem_team_TYPE_OP_to_all(shmem_team_t team, TYPE *dst, const TYPE *src, size_t nreduce);

- PRO: Compatible with PSHMEM
- CON: Increases the number of user-facing interfaces significantly
- MEH: PSHMEM support is burdensome but explicit (one API for each op/type pair)

1A + 2B

    typedef enum {
      SHMEM_OP_MAX,
      SHMEM_OP_MIN,
      SHMEM_OP_SUM,
      // ...
      SHMEM_OP_XOR,
    } shmem_op_t;
    void shmem_team_reduce_to_all(shmem_team_t team, TYPE *dst, const TYPE *src, size_t nreduce, shmem_op_t op);
    void shmem_team_TYPE_reduce_to_all(shmem_team_t team, TYPE *dst, const TYPE *src, size_t nreduce, shmem_op_t op);

- PRO: Somewhat compact user-facing API
- CON: Users still have to decide between type-generic and typed API
- MEH: PSHMEM support is reduced only to one per type

1B + 2A

    void shmem_team_OP_to_all(shmem_team_t team, TYPE *dst, const TYPE *src, size_t nreduce);

- PRO: Somewhat compact user-facing API
- CON: PSHMEM support is unclear
- MEH: Requires C11 support

1B + 2B

    typedef enum {
      SHMEM_OP_MAX,
      SHMEM_OP_MIN,
      SHMEM_OP_SUM,
      // ...
      SHMEM_OP_XOR,
    } shmem_op_t;
    void shmem_team_reduce_to_all(shmem_team_t team, TYPE *dst, const TYPE *src, size_t nreduce, shmem_op_t op);

- PRO: Most compact
- CON: PSHMEM support is unclear
- MEH: Requires C11 support
