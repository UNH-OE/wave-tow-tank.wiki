There is a BNC connector on the side of the onboard electronics cabinet, which can be used to trigger (TTL level) instrumentation systems from the main motion controller. This can be useful for, e.g., starting data acquisition when the carriage reaches a certain position, or after a specified duration.

The trigger output is controlled by setting the `OUT1.16` variable in the Tow Tank (ACS) controller. For example, to set the trigger output high, one can execute `OUT1.16 = 1` from the SPiiPlus MMI terminal. 


## NI DAQ system

Note: If triggering multiple systems from the same circuit, including the NI 9188 chassis, it is recommended to use a falling rather than rising edge. This strategy is compatible with both the Vectrino and PIV system. 