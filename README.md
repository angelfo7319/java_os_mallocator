
# Java Memory Allocation Simulator

## Project Overview

This project explores memory management and allocation techniques commonly used in operating systems. It focuses on three memory allocation algorithms: First Fit, Best Fit, and Worst Fit.

The objective is to demonstrate how different allocation strategies distribute available memory among processes while considering memory utilization and fragmentation.

## Technologies Used

- Java
- BlueJ IDE
- Object-Oriented Programming
- File Input/Output (I/O)
- Data Structures
- Operating Systems

## Memory Allocation Algorithms

### First Fit (FF)
Allocates a process to the first available memory block large enough to accommodate its requested memory size.

### Best Fit (BF)
Allocates a process to the smallest available memory block that can accommodate its requested memory size.

### Worst Fit (WF)
Allocates a process to the largest available memory block.

## Project Structure

| File | Description |
|---|---|
| Mallocator2.java | Main Java source code |
| Minput.data | Available memory blocks |
| Pinput.data | Process memory requirements |
| FFoutput.data | First Fit allocation results |
| BFoutput.data | Best Fit allocation results |
| WFoutput.data | Worst Fit allocation results |

## Sample Input

The sample dataset contains three available memory blocks and three processes with different memory requirements.

| Process | Required Memory |
|---|---:|
| Process 1 | 110 |
| Process 2 | 250 |
| Process 3 | 300 |

## Sample Results

| Process | First Fit | Best Fit | Worst Fit |
|---|---|---|---|
| Process 1 | 300–410 | 300–410 | 1300–1410 |
| Process 2 | 410–660 | 410–660 | 300–550 |
| Process 3 | 1300–1600 | 1300–1600 | 1410–1710 |

The sample results demonstrate how different allocation strategies can assign the same processes to different memory locations.

## Key Concepts

- Memory management
- Resource allocation
- Algorithm comparison
- Memory fragmentation
- File processing
- Operating system fundamentals
- Problem-solving using Java

## Future Improvements

- Implement a graphical user interface.
- Allow users to enter custom memory and process requirements.
- Compare memory utilization across allocation algorithms.
- Implement additional memory allocation strategies.
- Add automated unit testing.

## Conclusion

This project demonstrates fundamental operating system concepts through the comparison of memory allocation strategies and their impact on resource distribution.
