# Delay ViconSDK Matlab

## Description
Measure the latency of the Vicon SDK in Matlab environment. 
The physical retroreflective markers are 10 and are randomly chosen and placed in the physical environmnet. 
The script runs on a Windows machine with NVIDIA GeForce GTX 760 graphics card, Nexus 2.10.3 and Matlab R2020a. 
The test lasts 5s because it uses 1000 samples at 200Hz (the last is set on Nexus). The function to measure the latency is a build-in function of the Matlab SDK: MyClient.GetLatencyTotal().Total . 
Conditions tested depend on streaming mode:
- MyClient.SetStreamMode( StreamMode.ClientPull ) -> Average latency is 0.006s; 


