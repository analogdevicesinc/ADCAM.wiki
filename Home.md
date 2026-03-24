# ADCAM Wiki

## Configuration

```  
ADCAM Evaluation Kit

(A)        (B)                              (C1)                                         (D)
Imager --> Single or Dual ADSD3500 --(1)--> Linux V4L2 Camera Sensor Driver (ADI) -(3)-> SDK w/ Depth Compute Library -(4)-> Tools
                                    |       (C2)                                    |
                                    |-(2)-> Linux V4L2 Capture Driver (SoC)       --|
```

ADCAM makes uses of three GitHub repos:

* The current [ADCAM](https://github.com/analogdevicesinc/ADCAM) repo: 
  * contains the evaluation kit source code.
* [ToF-drivers](https://github.com/analogdevicesinc/ToF-drivers/tree/main) (C2): 
  * contains Linux V4L2 Camera Sensor drivers for the NXP iMX-8MP, NVIDIA Jetson Orin Nano and the Raspberry Pi 5.
* [libaditof](https://github.com/analogdevicesinc/libaditof) (D): 
  * contains the SDK source code.

* (1) - I2C (or SPI - not supported by ADCAM, but an SPI ADSD3500 Camera Sensor Driver is available)
* (2) - MIPI; for the configuration see the **ADSD3500 Camera Integration Guide**.
* (3) - V4L2 between kernel space and the SDK in user space
* (4) - can be direct to **libaditof** C++ API calls or via the, included, **libaditof** Python bindings

Where (C1) is provided by the SoC Linux V4L2 driver stack.

## ADSD3500 Configurations

The ADSD3500 Linux driver provided at (C1) interfaces with the ADSD3500 via I2C or SPI. The ADSD3500 provides a register based API. The definition of this API and register functionality can be found at: [ADSD3500 API Wiki](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175x-adsd3500).

### Dual ADSD3500 Configuration

Dual ADSD3500 does all depth compute process.

#### Frame Data at (C2)

* VGA, QVGA and QMP - frame data is interleaved. In (D), the depth compute library de-interleaves frame data.
* MP - frame data is not interleaved.

### Single ADSD3500 Configuration

Single ADSD3500 does:

* Partial depth compute for ADTF3175D Megapixel.
* Full depth compute for everything else.

#### Frame Data at (C2)

* VGA, QVGA and QMP - frame data is interleaved. In (D), the depth compute library de-interleaves frame data.
* MP - frame data is interleaved and requires additional processing for depth, absolute brightness (AB) and confidence frame extraction.
