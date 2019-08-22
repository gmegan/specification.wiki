### Option 1: Continue on reading of document version from 7-22

The Teams spec document was partially read into record on 7-22-19. The reading stopped just before the API description of shmem_collect/shmem_fcollect (Section 10.9.6) and could pick up there.

This would mean that any changes made past this point would be read separately for special ballot.

Document in branch (226 commits ahead of openshmem:master)
- https://github.com/gmegan/specification/tree/teams-reading-20190722

Document pdf:
- [main_spec.pdf](https://github.com/gmegan/specification/files/3370697/main_spec.pdf)

### Option 2: Start new reading from beginning of document sent out 8-8

Since the 7-22 reading, there have been a number of fixes to formatting and phrasing, code bug fixes, and some clarifications and fixes of semantic descriptions. A document was sent out on 8-8 with 16 additional commits beyond the 7-22 document. 

These changes could be submitted either as a special ballot, or the document could be read from the beginning on 8-22 to make them part of the official teams proposal vote.

A diff of the two versions is here:
https://github.com/gmegan/specification/pull/148

Document in branch (242 commits ahead of openshmem:master):
- https://github.com/gmegan/specification/tree/teams-official-20190808

Document pdf:
- [main_spec.pdf](https://github.com/gmegan/specification/files/3483893/main_spec.pdf)

### PR 142 for removing error handling

The teams proposal has a section to describe error handling that may be better off removed since the section does not include any substantial improvement or change to the openshmem error handling methodology. It just describes the current state of error codes, which is mostly undefined.

The PR lives here:
https://github.com/gmegan/specification/pull/142

Question: When should this be read? Today? At the F2F for special ballot?

