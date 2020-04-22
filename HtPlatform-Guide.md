## Introduction

First, let's define some terms. The "HtPlatform server", is the program that manages the tasks (it's the same program as HyperTrainer). An "HtPlatform worker", is the program that listens to queue, and runs the tasks. The "HtPlatform server computer" is simply the computer on which HyperTrainer is running.

HtPlatform allows to submit jobs to remote computers. Computers are connected using SSH tunneling. HtPlaform workers will listen to the queue (or multiple queues) and execute jobs. To coordinate these workers, [Redis](https://redis.io/) is used. We need to start a Redis server, and expose its port to the worker computers, using SSH port forwarding. The redis server can be started on any computer, as long as the server and all workers can communicate with it. Typically, the Redis server will be started on the same computer as the HtPlatform server.

## Running a local worker

From inside the root of the HyperTrainer repo:

1. **Start the Redis server**  
   ```
   python start_redis.py
   ```
   This script is a wrapper around `redis-server`, that configures Redis according to the [[HyperTrainer configuration]].
2. **Start the worker**  
   ```
   python worker.py --hostname localhost
   ```
3. **Test the main queue** (`jobs`)  
   ```
   python check_rq.py
   ```
   You should see a job getting processed by the worker, and a message should be printed (default: `ping!`).

## Setting up workers on a network

0. **Prepare your workers**  
   Install HyperTrainer on each worker ([[Installing]]), and gather the list of hostnames of those workers. Specify the list of hostnames in the [[HyperTrainer Configuration]]. You can get a computer's hostname by running `hostname` in the terminal.  
At this point, _you must be able to connect to each worker_ using `ssh WORKER_ADDRESS`. If you can't, please make sure that the worker's ssh server is running and configured properly.
1. **Start the Redis server**  
   On the HtPlatform server computer, run:  
   ```
   # cd into HyperTrainer source directory
   python start_redis.py
   ```
   This script is a wrapper around `redis-server`, that configures Redis according to the [[HyperTrainer configuration]].
2. **Start a worker**  
   First, on the server computer, establish an SSH tunnel with the worker computer:
   ```
   ssh -R 6380:localhost:6380 WORKER_ADDRESS
   ```
   6380 is the default Redis port. If you changed this value in [[HyperTrainer configuration]], use this new
   value here. This step allows the worker to communicate with the Redis server. 

   On the worker computer, run:
   ```
   # cd into HyperTrainer source directory
   python worker.py
   ```
3. **Test the main queue** (`jobs`)  
   On the server computer, run:
   ```
   # cd into HyperTrainer source directory
   python check_rq.py
   ```
   On one of the workers, you should see a job getting processed, and a message should be printed (default: `ping!`).
4. **Test a specific queue** (worker specific queue)  
   By default, each worker listens to a queue named after it's own hostname.  
   On the server computer, run:
   ```
   # cd into HyperTrainer source directory
   python check_rq.py --queue QUEUE_NAME
   ```
   On the appropriate worker (or any that listen to this queue), you should see a job getting processed, and a message should be printed (default: `ping!`).