# WG Meeting Notes

### 4 October 2018

- Nonblocking collective operations should be a separate discussion and PR from other updates, since this is a significant semantic change

- Team alltoalls function should be added and alltoalls deprecated

- Portable types for collectives. For example, replace alltoall8/16/32/64 with types. Also, bitwise collectives are using types without standard binary representation. This can be a separate PR on top of existing proposal.

- Related to typing, since collectives are already slow, maybe adding datatype as argument makes more sense. With RMA, performance can be better with specific function per type.

- Examples for reduction operations mix C types and fixed width types. Fix these examples to be portable


