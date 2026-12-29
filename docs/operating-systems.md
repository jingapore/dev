# Memory management

Each process typically gets its own table mapping virtual address to physical address. (Why typically, or is it always?)

Pages as opposed to granular memory reduce MMU size requirements. The downside is fragmentation, since a process that wants 1 byte will get the whole page (e.g. 4kb) as allocation of physical pages to processes are done on a page-basis.

Page tables further reduce the space needed. How so?

