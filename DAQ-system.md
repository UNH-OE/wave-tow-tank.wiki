<img width="60%" align="right" src="https://lh3.googleusercontent.com/LWS-VWJKgjVtHlEL5nhks0UCN2-_JbHyFFgx1k5xrEh41t_MLahbkUgvGOtUE0S6i54EkSat6LC6UqYx0ZeV8XOxgIX00jEao7hgPsSFx5CyILtNIzxIIW0O1ynlGGbhPq7w4Cj5ZHiz3y4l2NEO0U00pxvrjXIw7mWCd_a6V_-6Y-pUU_XbIXWBlexHxollpsWKh11zkAY1mxNloEqri06CNQTbfcBiGrQ5R7a5qok9oJBv8z1CIfRjss6RCdYkJECxzWMZk--Wt-PN88oQa_Cx6E2Q8d-QWvM_KM39Q6vgSOC3-cS-WAIpNHEzmHEywMNsvAdXuO5n3WP61HlZUbJupDhhc4XxwZXGWVDMVvlLBGZ5ypqMVF7eKkotyWco8vp0uLOYManMgh3lNc_I4Baemvj0S65ezCbSl4bWBJpgJ-MAOcSEZOvRJTXJ9_dRQoNY31mohKP76Chh8YDIbstLOKyjiHPQ_xewVSls-DaXEvLpKou-WpDV9uWPc9yV77knVJEGIvx_KFBGiSKZpH5k6Oo86AsGA-Fl8pv_PmB_NdBvaZXYfMzhqu59pp_G3GIaIQ=w989-h922-no">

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
