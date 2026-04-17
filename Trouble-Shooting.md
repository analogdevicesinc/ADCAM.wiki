1. Ensure follow the Quick Start Guide carefully. Skipping will result in the system not working.
2. The next likely issue is the MIPI flex cable or power to the ADCAM.<br> Run the following command in the terminal: **dmesg | grep adsd3500**
   If you do see an error: 
   * Check the power to the ADCAM - if the red LED (on the right side facing the ADCAM) is on there is a power issue,
   * Ensure the MIPI cable is seated properly and
   * Try another cable since the current one _may_ be damaged.
