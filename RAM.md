# RAM
**RAM** is a PPC device, attached to ports from 1 to 1.9999..... it gives access to some memory interaction (allocate/free)

| port 	| read       	| write   	|
|------	|------------	|---------	|
| 1    	| DevCTRL    	| DevCTRL 	|
| 1.1  	| AllocInfo (is cell allocated or not) 	| AllocInfo for cell at data_received   |
| 1.2   | Last allocation address or error code           	|  allocate data_received cells       	|
| 1.3   |            	|    free allocated memory starting at data_received address    	|
|      	|            	|         	|