# Procedures

1. **Attach infrared markers** to the XR devices following the hardware guide.  
2. **Start the mocap server** to collect the ground-truth pose data.  
3. **Deploy and run applications** on the XR devices in order to:  
   - Perform time synchronization.  
   - Collect the estimated pose from the XR devices.  
4. **Perform slow and steady head movements** in a feature-rich environment.  
5. **Run the extrinsic calibration Jupyter Notebook** to:  
   - Compute the translation transformations between the mocap and device coordinate frames.  
   - Optionally adjust the initial search space. It is recommended to begin with a larger search space and then refine it for more precise results.  
6. **Save the transformation matrix** for further analysis.  
