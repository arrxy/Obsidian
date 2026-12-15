### Hardware Basics
Some common terminologies/concepts
- ***Caching***: Accessing data in main memory is faster than reading it from disk. Caching keeps frequently used disk data in main memory so it can be accessed faster.
- ***Seek Time***: Seek time is the time it takes the disk head to reach the data, typically about 5 ms, during which no data is transferred. Storing related data contiguously reduces seeks. In this example, reading 10 MB takes 0.2 s in one chunk versus up to 0.7 s across 100 scattered chunks.
- ***Transfer Time***: The transfer per byte is the rate of transfer from disk to memory when the head is in the right position.
- Operating systems generally read and write entire blocks. Thus, reading a single byte from disk can take as much time as reading the entire block. Block sizes of 8, 16, 32, and 64 kilobytes (KB) are common. We call the part of main memory where a block being read or written is stored a buffer.
- The system bus transfers data from disk to memory, leaving the processor free to work during disk I/O. With efficient decompression, reading and decompressing a smaller file can be faster than reading it uncompressed.
- Servers used in IR systems typically have several gigabytes (GB) of main memory, sometimes tens of GB. Available disk space is several orders of magnitude larger.
### Blocked  sort-based indexing
