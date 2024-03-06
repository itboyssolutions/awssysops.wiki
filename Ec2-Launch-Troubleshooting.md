
 InstanceLimitExceeded - Reached limit of max number of vCPU per region <br>

**Solution** - Launch in another region or Get your Limit Increased. <br>
InSufficientInstanceCapacity : AWS does not have enough on-demand capacity in that AZ. <br>
<br>
**Solution**
<br>
&emsp; 1. wait for gew minutes and try again.<br>
&emsp; 2. Reduce number of request if creating more than 1.<br>
&emsp; 3. Also can launch in another Region. <br>

#Instance Terminated Immediately (Pending to terminated) <br>
<br>
**Reasons** <br>
1. You have reached your EBS Volume Limit.<br>
2. An EBS Snapshot is corrupt. <br>
3. Volume is encrypted and you do not have access to KMS Key. <br>




