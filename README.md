# Delay ViconSDK Matlab

## Description
This script measures the latency of the Vicon SDK in Matlab environment. 

The physical retroreflective markers are 10 and are randomly chosen and placed in the physical environmnet. 

The script runs on a Windows machine with NVIDIA GeForce GTX 760 graphics card, Nexus 2.10.3 and Matlab R2020a. 
The test lasts 5s because it uses 1000 samples at 200Hz (the last is set on Nexus). 
The SDK uses the localhost because Vicon hardware and Matlab software are on the same machine.


The function to measure the latency is a build-in function of the Matlab SDK, i.e. MyClient.GetLatencyTotal().Total . 
The delay is not dependent on the selected sampling frequency, but it's a time interval added to that.
Conditions tested depend on streaming mode:
- MyClient.SetStreamMode( StreamMode.ClientPull ) -> Average latency is 0.0046[s] +/-0.0006[s]; 
- MyClient.SetStreamMode( StreamMode.ClientPullPreFetch ) -> Average latency is 0.0046[s] +/-0.0008[s];
- MyClient.SetStreamMode( StreamMode.ServerPush ) -> Average latency is 0.0048[s] +/-0.0016[s];

