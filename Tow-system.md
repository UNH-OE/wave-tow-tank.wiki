![Overview of the tow tank systems](http://i.imgur.com/y0xwOat.jpg)

The tow tank was originally built in 1996. The tow tank's linear motion, control, accessories, and data acquisition systems were upgraded in 2011--2012 with funding from a DOE infrastructure grant. For operating instructions, see [[Tow system operation]].


## Specifications summary

| Spec | Value |
|------|-------|
| Max tow velocity<sup>1</sup>  | 3 m/s |
| Max acceleration<sup>2</sup> | 2 m/s²  |
| Max steady tow force<sup>3</sup> | 5400 N |
| Carriage travel (changes with the [[YZ traverse]] installed) | ~ 26 m |
| Maximum onboard weight<sup>4</sup> | 2000 N (450 lbf) |
| Maximum pitching moment<sup>4</sup> | 10800 Nm |
| Levelness of master guide shaft | Within ~0.1" over entire travel (can be fine-tuned via rail mounting studs) |

<sup>1</sup>Note that this is the design spec, and that the system has only been tested in practice up to 2 m/s.

<sup>2</sup>Note that this is the design spec, and that the system has only been tested in practice up to 1.5 m/s².

<sup>3</sup>Note that this is the design spec, and that the system has only been tested in practice up to 3500 N.

<sup>4</sup>This value was calculated based on linear guide and belt strength. For carriage strength, refer to [Darnell (1996)](https://drive.google.com/file/d/0BwMVIAlxIxfZaHg3Yl9RekltUEk/view?usp=sharing).


## Linear guides

<a href="http://i.imgur.com/3ZMbxBp.jpg">
<img src="http://i.imgur.com/3ZMbxBp.jpg" width="400px" align="right" alt="Master-side linear shaft detail.">
</a>

The linear guide system consists of Thomson 1.25" 440C stainless steel linear linear shafts and Thomson Super Smart Self-Aligning Linear Bearings. The shafts are mounted via grade 5 3/8"-24 threaded rods. Mounting holes for the threaded rod were drilled into the existing slave-side aluminum angle, while on the master side custom steel angles were added. These angles were mounted to the existing steel mounting pads via custom tubular adapter blocks. This mounting configuration means the linear shafts are adjustable in all 3 dimensions for fine tuning of rail straightness and levelness.


## Carriage

<a href="https://cloud.githubusercontent.com/assets/4604869/11964162/bad6981e-a8b9-11e5-8bf3-5d253f2ecbc9.png">
<img src="https://cloud.githubusercontent.com/assets/4604869/11964162/bad6981e-a8b9-11e5-8bf3-5d253f2ecbc9.png"
align="right", alt="Carriage with turbine test bed and YZ traverse installed", width="400px">
</a>

The carriage is a modified version of the original. The previous design used plastic wheels, which were cut off, and various parts were designed to mount the pillow block linear bearings. 

The carriage is also covered in ThruFlow decking. The pieces are labeled and installed according to Figure 3.

A secondary carriage---the [[YZ traverse]]---is also available for automatically positioning devices in the y- and z-directions.

![Carriage decking layout](http://i.imgur.com/zh7QZPR.png)

**Figure 3:** Carriage decking layout.


## Motion and control system

The tow motion is actuated by a Kollmorgen AKM82 servomotor through a 10:1 gearbox driving a 40-tooth BrecoFlex timing belt pulley. The pulley drives a 7.5 cm wide BrecoFlex ATL-20 (20 mm pitch) polyurethane timing belt with steel tension members.

The motor is powered by a Kollmorgen S700 servo drive, which is controlled over the EtherCAT fieldbus by an ACS NTM 8-axis network master motion controller. 

The belt runs through two nearly identical custom-designed pulley housings on each end, with a sectioned timing belt housing in between. All belt sliding surfaces are covered with 0.020" thick self-adhesive [UHMW](https://en.wikipedia.org/wiki/Ultra-high-molecular-weight_polyethylene) plastic. The adhesive is a pressure sensitive heavy duty acrylic.

The belt is tensioned by a tensioning assembly consisting of a base plate, joining bracket that attaches to the carriage, and two BrecoFlex tensioning clamp assemblies. 

### Drive belt

All values calculated using BrecoFlex literature. 

| Spec | Value |
|------|-------|
| Maximum force on belt member | 23625 N |
| Allowable peripheral force due to tooth shear | 11160 N |
| Allowable torque due to tooth shear | 1418 Nm |
| Allowable drive power due to tooth shear | 33.3 kW |
| Spring constant | 2538 N/in | 


### Tow controller cabinet

The tow controller cabinet, designed and built by Minarik, contains the (ACS NTM) main motion controller, S700 (tow servo) drive, and various safety relays. Later a Moxa IA5150A serial server was added (see [[maintenance, repairs, changes]] for details) to allow tuning the S700 drive via RS232 from the Tow Tank PC. 


### Linear encoder

A Renishaw LM10 linear encoder is mounted to the carriage, which reads pulses from a magnetic tape on the master-side linear guide mounting angles. The encoder can be connected directly to the S700 (tow) drive for secondary feedback, or used to measure carriage position with the DAQ cube's 9411 module. The encoder outputs an RS-422 A-quad-B signal with 10 micrometer resolution.


## Onboard accessories

There is an electronics cabinet on the tow carriage containing various network connections, AC power outlets, and additional motor drive interfaces. For more details, see [[onboard accessories]].


## Data acquisition

Data can be collected using the ACS controller or (more commonly) the NI hardware in the [[DAQ cube]]. Also see [[instrumentation]]. 


## Host PC

The tow system interfaces with the Tow Tank PC. See [[computers]] for details.