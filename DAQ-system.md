<img width="65%" align="right" src="https://lh3.googleusercontent.com/zBqTQnPuVzXtN8Y9NAerBouyh3zaeJz1tZnuC2Rb22o6urg_u-rdYX9-Kynrh26r8lhOPE279q2wylTHK059jfayECS6wXn3a9U-a2MK8JRs71P-50b7H1a5GlBx7X0JW7tGHRE311MW9ewayRi5Q-neTKWkh2BtyRrZWJARZnwPcQNxrWLPPUMi8CiDPmCxrVxEVffyBXT6CkBsB51_Jty0q_CvbViOhn1lNQ8IPS5RdBwSdpnnEjX0x9dW-6I6PzVEDeAmXgPFL_5Cq3Exdmp8XbTX_RPW_g5yQGXm7AgrVsiEKNi2dT3u-UtKWMiKTVcbC8FEViSjxlxPjapygOCxd3joRFWjBTKorETesXy-vgSNxG9dw6kzB3AxasCP79kTcy93ZoS5hwtUwcjQBRn4tQeog-IJWk9FQoEzMh6mlCUyxFW14qnPArsBu0UYHfFU3VK1RVMyTGVvAClmCjLjzt_p0R8Qb4QYvlxo13GVwrdeYedS143QCOiiFKS9msmXlYLib9wUZBUIEOsagFN2iNdV5MgN2gzNPjX5bTXWkIihlbvsuRBVTUgKdV2xsazOuQ=w1450-h966-no">

This page contains technical details on the wave/tow tank's DAQ system. For operating instructions, see [[DAQ system operation]].

The data acquisition "cube" is an evolution of the old cube, and now it's not really a cube. It has been significantly reduced in size since an on-board computer is no longer required as of the [[2012 DOE grant upgrades]]. Normally the DAQ Cube is attached to the on-board electronics cabinet, but can be removed for remote applications. 


## Components

* National Instruments 9188 CompactDAQ Ethernet chassis
  * National Instruments 9205 analog voltage measurement module
  * National Instruments 9237 bridge measurement module
  * National Instruments 9401 counter module and breakout terminal
  * National Instruments 9411 differential encoder counter module
* Quatech ESE-100D 8 port Ethernet serial server
* Mean Well DC power supplies: 5 V, 12 V, 24 V
* StarTech.com IES5100 Ethernet switch
