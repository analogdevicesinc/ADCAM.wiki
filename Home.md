# ADCAM Wiki

## Repos

* https://github.com/analogdevicesinc/ADCAM
* https://github.com/analogdevicesinc/ToF-drivers
* https://github.com/analogdevicesinc/libaditof

## Documentation References

* Repo documentation covering: ADCM, ToF-drivers and libaditof
  * [ADCAM eval kit documentation Wiki](https://github.com/analogdevicesinc/ADCAM/wiki)
  * [ADSD3500 Linux V4L2 Camera Sensor driver used by the ADCAM eval kit: ToF-drivers](https://github.com/analogdevicesinc/ToF-drivers/wiki)
  * [SDK used by ADCAM eval kit: libaditof](https://github.com/analogdevicesinc/libaditof/wiki)
  * Doyxgen documentation when ADCAM eval kit is built.

* Eval kit usage documentation 
  * The ADCAM eval kit documentation is in the repo as a markdown file. Refer to the ADCAM-CameraKit markdown in the **doc/user-guide** folder for your release in the **ADCAM** repo. For example, [see here](https://github.com/analogdevicesinc/ADCAM/blob/main/doc/user-guide/ADCAM-CameraKit-020.md)

* Other
  * [ADSD3500 API Wiki](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175x-adsd3500)
  * Apps notes package (contact your ADI FAE).

## Configuration

```  
ADCAM Evaluation Kit

(A)         (B)                    (C1)                                         (D)
Imager <--> Dual ADSD3500 --(1)--> Linux V4L2 Camera Sensor Driver (ADI) -(3)-> SDK w/ Depth Compute Library -(4)-> Tools
 with        |             |       (C2)                                    |
 NVM --------|             |-(2)-> Linux V4L2 Capture Driver (SoC)       --|
```

ADCAM makes uses of three GitHub repos:

* The current [ADCAM](https://github.com/analogdevicesinc/ADCAM) repo: 
  * contains the evaluation kit source code.
* [ToF-drivers](https://github.com/analogdevicesinc/ToF-drivers/tree/main) (C2): 
  * contains Linux V4L2 Camera Sensor drivers for the NXP iMX-8MP, NVIDIA Jetson Orin Nano and the Raspberry Pi 5.
* [libaditof](https://github.com/analogdevicesinc/libaditof) (D): 
  * contains the SDK source code.
  * Note, the depth compute library dynamically links to libaditof.

* (1) - I2C (or SPI - not supported by ADCAM, but an SPI ADSD3500 Camera Sensor Driver is available)
* (2) - MIPI; for the configuration see the **ADSD3500 Camera Integration Guide**.
* (3) - V4L2 between kernel space and the SDK in user space
* (4) - can be direct to **libaditof** C++ API calls or via the, included, **libaditof** Python bindings

Where (C1) is provided by the SoC Linux V4L2 driver stack.

## ADSD3500 Configurations

The ADSD3500 Linux driver provided at (C1) interfaces with the ADSD3500 via I2C or SPI. The ADSD3500 provides a register based API. The definition of this API and register functionality can be found at: [ADSD3500 API Wiki](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175x-adsd3500).

ADCAM uses a dual ADSD3500 configuration, which does all depth compute processing.

#### Frame Data at (C2)

* VGA, QVGA and QMP - frame data is interleaved. In (D), the depth compute library de-interleaves frame data.
* MP - frame data is not interleaved; confidence frames are not included.

## Depth Compute Library

At this point the Depth Compute Library only performs de-interleaving on the QMP. While de-interleaving is a simple operation, we kept the depth compute library since we will be adding new algorithms in the future. Removing the depth compute library would have caused unnecessary churn in the source code.

The depth compute library is included in the eval kit binaries when installed. Use of this distribution is limited to evaluation. For non-eval version of the depth compute library please contact your ADI FAE.

You can get the two depth compute libraries from here: ~/ADI/Robotics/Camera/ADCAM/0.2.0-a.1/libs/lib
* libtofi_config.so
* libtofi_compute.so