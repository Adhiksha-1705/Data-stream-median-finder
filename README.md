# Data-stream-median-finder
It maintains two heaps: a max-heap for the lower half of numbers (largest small value at top) and a min-heap for the upper half (smallest large value at top). New numbers are added by first pushing to the max-heap, then balancing by moving elements if needed to keep heap
