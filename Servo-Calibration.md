# Servo Calibration

## The Goal

The goal if this step is to make sure we know exactly at which pulse width the servo moves to which angle create a table for that and feed this information to our lidar system later on to be able to accurately control the servos.

This step will be done on both servos since both of them might yield different results.

## The Servo Params

Coming straight from the manufacturer [website](http://www.towerpro.com.tw/product/sg90-analog/) and some [blogs](http://reefwingrobotics.blogspot.com/2017/02/raspberry-pi-and-towerpro-sg90-micro.html) i got the following params:

* **Dead band width** = 1us
* **PWM Frequency** = 50Hz

## The Setup

<img src="https://lh3.googleusercontent.com/qY14u-FIWlLBUMQqmA-gXsTQIAkJ5OYD7y8HXiyIULJZNXBXR7uQWdxjx0pSjqNo3nG2KcMpetjgYGYkW46RwBIzDPU_mVTa5OkDvthoTWuEAiUjbg09MHeayagQZZTPZanzy5iTCI2X9jg3c-0xgVdoDg8Ft_8tz1ML51AS2q_s9rD8tenodgaL1RNd6cuV3SdZE1sGOKkyeB_oWhNExHmqJdWjMkdX0Zt5N4ezCHkAIWAkrclAwqOrgJ-vgNu2k1hgQHk1TFI4mALEBN_XvYosVDFD_a6XMM4BsXljSVAX6FnBl26Bsccl5_xrQPj3_v_dKy4CuNPVkaFoDcHoqtGeN_ScUL2kD99M9-J5vyin1zMF-BkAmliJN5G4vWX4q6IFav8bICEWOnaq17D5KJ0NGK0pJ3HJdxs7I-TbuuFgJD6sg78LB_9h-2VDx1RFBUHDLxQnciZ09uuSNdgtcbVjVGM09zv5sBHssbAZewYBPUxOWrei7y-TXMxRuDot4_eZF7SaQyKAtohT-SbIGW9Np9Cokfp0GAcaCY3D28IWMi6-scOC8ww-9TXPzi85uE9XoWyQURpNkBjdPfXTvpdcxuTie4A9yjC190QwmCJBChld8Pv3Pk1L1yxb-qMJAlE7i4h6eVDBPWmphXwuDZ8DAIadRMXL=w731-h974-no" width="300"/>

I am using the **PCA9685** to create the pulse width modulation for the servo. 

Since the frequency is set to **50Hz** and the PCA9685 divides the pulse to **4096** steps that we can tell the driver at which step we are high and which step we are low giving a step width of **4.88us**.