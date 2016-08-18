Devopen is an integration environment to develop and operate SDN based networks.

## Overview of the Architecture

TBD

## Overview of RESTful APIs

Devopen provides RESTful APIs between front-end and back-end to support basic functions. There are three groups of RESTful APIs. They are responsible for different abstraction layers.

- [Function Instances Management APIs](https://github.com/snlab/MapleIDE/wiki/Function-Instances-Management-APIs)
    - Read information of registered functions
    - Delete function
    - Register a new function (*)
    - Read state of function instances
    - Submit new function instance
    - Delete function instance
    - Update function instance (*)
- [Maple Apps Management APIs](https://github.com/snlab/MapleIDE/wiki/Maple-Apps-Management-APIs)
    - Load new maple app
    - Unload maple app
    - Update maple app
    - Read maple app queue
    - Update maple app queue
    - Read trace tree
- [Network Management APIs](https://github.com/snlab/MapleIDE/wiki/Network-Management-APIs)
    - Read network information (topology and inventory)
    - Write flow table and meter table
    - Delete flow and meter
    - Update flow and meter
    - Traffic statistics (node / port / flow)
