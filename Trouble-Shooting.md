1. Ensure follow the Quick Start Guide carefully. Skipping will result in the system not working.
2. If all else fails, the next likely issue is the MIPI flex cable or power to the ADCAM. Run the following command and not any errors that may show. If you do see an error: Check the power to the ADCAM and ensure the MIPI cable is seated properly and try another cable since the current one may be damaged.
```Console
$ dmesg | grep adsd3500
```
