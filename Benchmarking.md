**Benchmarks from 11DEC15**
> **Results:**
> * 77GB of data processed in a 32 hour period
> * All images size were around 2.108MB
> * If we divide 77000 / 2.108 = 36527 files processed in 32 hour

### Google Cloud

If we operate  "Google Cloud Platform Pricing Calculator"
https://cloud.google.com/products/calculator/# 

> **Notes:**
> * 48 Servers with an instance type of n1-standard-8 (vCPUs: 8, RAM: 30GB)
> * 8 cores X 48 instances = 384 cores used.
> * One SSD 375GB
> * Over a 32 hour period. 

Estimated cost $787.20 for 32 hours at about $24.6 per hour. 

![](http://i.imgur.com/vFFMGyN.png)


### Amazon AWS

Using Amazon Web Serves -  SIMPLE MONTHLY CALCULATOR
http://calculator.s3.amazonaws.com/index.html

> **Same settings as google:**

> * Instance type = Linux on m4.2xlarge = 8 cores, 32GB RAM cost: $ 0.188  hourly Total = $791.49 / 32 hours = $24.73 per hour

![](http://i.imgur.com/FqQcjZK.png)

Using processing time calculator excel sheet   

https://www.dropbox.com/s/w3molyirdnks54n/Benchmarks_Calculator.xlsx?dl=0

(Dropbox link) select; No thanks, continue to view → then download (upper right corner)  
View the link below, YouTube Video tutorial.


https://www.youtube.com/watch?v=rCJdhVBXCYg







