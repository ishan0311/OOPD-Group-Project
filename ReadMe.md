**# Cellular Network Simulator (2G / 3G / 4G / 5G)**



**# Overview**

This project implements a \*\*Cellular Network Simulator\*\* using C++ and Object-Oriented Programming concepts such as \*\*inheritance, polymorphism, data abstraction, encapsulation, templates, and exception handling\*\*.  

The simulator calculates network capacity and device allocation based on different wireless standards and real network constraints.



It evaluates:

\- Spectrum limitation per generation

\- Core processing capacity based on message load

\- Overhead generated every 100 messages

\- MIMO-based antenna reuse and channel reuse

\- Users occupying each specific frequency channel

\- Required number of cores for full 4G/5G utilization



The simulator uses a custom low-level \*\*basicIO\*\* library that communicates via raw Linux Syscalls instead of standard C/C++ IO libraries.



---



**#Project Structure**



├── include/

│ ├── basicIO.h

│ ├── Simulator.h

│ ├── CellTower.h

│ ├── CellularCore.h

│ ├── Protocols.h

│ ├── UserDevice.h

│ ├── FixedArray.h

│ ├── SimulationException.h

│

├── src/

│ ├── basicIO.cpp

│ ├── Simulator.cpp

│ ├── CellTower.cpp

│ ├── CellularCore.cpp

│ ├── Protocols.cpp

│ ├── UserDevice.cpp

│ ├── main.cpp

│

├── asm/

│ └── syscall.s

│

├── Makefile

└── README.md





**#Network Technology Parameters**



| Generation | Messages per User | Channel Size | Users per Channel | Antennas |

| ---------- | ----------------- | ------------ | ----------------- | -------- |

| \*\*2G\*\*     | Data-5 / Voice-15 | 200 kHz      | 16 users          | 1        |

| \*\*3G\*\*     | 10                | 200 kHz      | 32 users          | 1        |

| \*\*4G\*\*     | 10                | 10 kHz       | 30 users          | Up to 4  |

| \*\*5G\*\*     | 10                | 1 MHz        | 30 users per MHz  | Up to 16 |













**#Simulation Inputs**



Input	                                            Meaning

Max core messages	                            Processing limit of cellular core

Overhead per 100 messages	                    Additional overhead system load

Number of users					    Total devices in simulation

Traffic type	                                    1=Data, 2=Voice, 3=Both

Generation	                                    2G, 3G, 4G, 5G

Bandwidth (kHz)					    Available bandwidth

Antennas	                                    For 4G/5G MIMO

Inspect channel	                                    Show users per channel





**#Spectrum Limit**



channels = (bandwidth\_kHz / channelBandwidth\_kHz) × antennas

maxUsersBySpectrum = channels × maxUsersPerChannel





**#Core Load With Overhead**



realMessages += messagesPerUser

overheadBlocks = realMessages / 100

overheadTotal = overheadBlocks × overheadPer100

totalMessages = realMessages + overheadTotal





**#Cores Required for Full Utilization (4G/5G)**



coresNeeded = ceil((maxUsersBySpectrum × messagesPerUser) / coreCapacity)





**#Example Test Case**



Example 2G Run

Core limit: 60

Overhead per 100: 0

Bandwidth: 200 kHz

Antennas: 1

Traffic: Data only

Users: 50



**Result:**

Users supported: 12 (core constrained)







**#Build Instructions**

make //for compiling 



**#Run Debug executable**

./sim\_debug //for debug executable 

./sim\_opt //for optimized executable 



**#Clean all binaries**

make clean







**#Author**

1)Ishan Agrawal(MT25025)

2)Himanshu(MT25068)

3)Mihir gupta(MT25030)



**#References**



1)Cellular Communication Theory (TDMA, CDMA, OFDM, MIMO)

2)Generic algorithmic examples from open networking texts

3)AI Model for various tasks.



