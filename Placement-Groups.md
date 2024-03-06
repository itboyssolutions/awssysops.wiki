When you want control over the placement of your Ec2 instance on hardware of AWS.
 Cluster PG : All instance on same hardware - Low latency - with in a single AZ
               + Same Rack - Same AZ - 10 Gbps network
               - If rack fails, all the ec2 instances will be failed. 
      use case - A job needs to be completed very fast.
                 Applications need extremally low latency.

 Spread PG : Instances on different hardware - Max 7 Instance per AZ - For Critical apps
           + Minimize the Failure risk. 
           + Span across multi AZ
           + Reduced risk if H/W 1 is failed. 
           - Limit of 7 Instance per AZ
           Use case
 
  Partition PG - Similar to spread - 