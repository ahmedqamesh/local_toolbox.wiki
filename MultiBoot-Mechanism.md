## Basics of MultiBoot and Fallback
The FPGA application triggers a MultiBoot operation, causing the FPGA to reconfigure from a different bitstream. <br>

![Screenshot from 2023-05-31 16-23-58](https://github.com/ahmedqamesh/local_workspace/assets/8536649/8f157af4-db57-4989-a9f1-32b4725d2996)

**Conditions that Trigger Fallback**:
1. **IDCODE error** 
2. **Cyclic redundancy check (CRC) error**
3. **Watchdog timer timeout error**


we will be creating two images — one gold image that can be fallen back to, and another which can be overwritten and updated if required in the field.