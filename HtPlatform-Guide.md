## Setting up

1. Start the Redis server  
   On the HyperTrainer client computer, run:  
   ```
   redis-server --port 6380
   ```
2. Start the worker  
   Establish an SSH tunnel with the worker computer:
   ```
   ssh -R 6380:localhost:6380 WORKER_ADDRESS
   ```
   On the worker computer, run:
   ```
   # cd into HyperTrainer source directory
   python worker.py
   ```
3. Test the main queue (`jobs`)  
   On the client computer, run:
   ```
   # cd into HyperTrainer source directory
   python hypertrainer/htplatform.py test
   ```
   On one of the workers, you should see a job getting processed, and a message should be printed (default: `ping!`).
4. Test a specific queue (worker specific queue)  
   By default, each worker listens to a queue named after it's own hostname.  
   On the client computer, run:
   ```
   # cd into HyperTrainer source directory
   python hypertrainer/htplatform.py test --queue QUEUE_NAME
   ```
   On the appropriate worker (or any that listen to this queue), you should see a job getting processed, and a message should be printed (default: `ping!`).