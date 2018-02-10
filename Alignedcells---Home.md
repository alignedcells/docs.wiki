# Aligned cells

Data analytics microservice. Provides a container with ready to use analytcs platform.

 - easy to use, container's architecture 
 - fast, powered by columnstore database
 - powerfull, rich UI, charts, compare function 
 - Windows/Linux supported 



## Live examples 
 - [Sales data analytics](google.com)
 - [Terrorists attacks analytics](google.com)

## Installation
1. Install latest version of docker or kubernetees. 

2. Execute command line 

```docker run -d --name analytics -p 8080:80 alignedcells/analytics```

_-p 8080:80  meaning 8080 port will be used to access service. 8080 can be changed_

3. Open your browser and follow the link [http://localhost:8080](http://localhost:8080)

4. Service supplied with 1 sample dataset to play with 

## Prepare your data 

Use .cvs

### Use Rest API to keep data up to date

