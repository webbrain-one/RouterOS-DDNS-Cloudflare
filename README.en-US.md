

# RouterOS-DDNS-Cloudflare
RouterOS script for Cloudflare DDNS using API_Token as authorization.  

### 1. Environment Preparation  
1. You need to import `JParseFunctions` into RouterOS's `scripts`.  
After importing, run the following command in the RouterOS terminal:  
`/system script run "JParseFunctions"; global JSONLoad; global JSONLoads; global JSONUnload`  
2. Obtain API_TOKENS from Cloudflare.  
Note: This script does not require your API_KEY or email.  
An `API_TOKENS` with `Edit zone DNS` permission is sufficient to complete the task.  
3. Import `ros-ddns-sample` into RouterOS's `scripts`.  
You may want to rename and copy this file if you need to create multiple DDNS records.  

### 2. Using the Script  
1. Modify the corresponding key-value pairs according to the prompts in the `ros-ddns-sample` file.  
You need to input `uniqueID`, `WANInterface`, `CFdomain`, `CFzone`, `TTL`, `CFproxied`, and `CFapitoken`.  
2. `uniqueID` must be unique. It is used to record the `zoneID` and `domainID`.  
Setting the same `uniqueID` for multiple DDNS scripts will cause DNS records to be updated incorrectly.  
3. The unit for `TTL` is seconds.  
4. `CFproxied` is used to toggle `Cloudflare's DNS Proxy` feature (orange cloud icon).  
5. Enter the target interface name to obtain the IP in `WANInterface`.  
(For PPPoE dial-up, enter the PPPoE interface name.)  

### 3. Cleanup  
1. Run `$JSONUnload` in the RouterOS terminal.  
This will automatically clear all global variables loaded by `JParseFunctions`.  
2. Run `set $CFarray` in the RouterOS terminal.  
This will delete the global variables loaded by this script.  

### 4. Troubleshooting  
1. Almost all exceptions can be resolved by removing the `CFarray` global variable.  
Run `set $CFarray` in the RouterOS terminal.  
After this, the script will re-fetch the `zoneID` and `domainID` on its next run.  
2. Feel free to submit other issues in the issue tracker.  

# Thanks: 
https://github.com/Winand/mikrotik-json-parser  
https://github.com/kiss2u/ros-cloudflare-ddns
