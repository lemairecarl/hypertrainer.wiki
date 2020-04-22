### A worker is able to run jobs, but in HyperTrainer they always have Waiting status

This is probably because you did not add the hostname of the worker to the list of worker hostnames of the server. Edit the [[HyperTrainer Configuration]] to reflect this.