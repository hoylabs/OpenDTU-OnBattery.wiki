## Is it possible to have 2 solar panels directly on the HOYMILES and connect the other 2 inputs to the 48v battery system?

No, this is not supported. 
(we talk about a 4 input, two MPPT version, eg HM-1500) 
The HOYMILES in this setup will only "coincidentally" cover your household consumption exactly when the solar panels can provide enough power. 
At night this will not work **because only about 50% of the power limit can be reached (two inputs out of four are used). **

The set limit to the HOYMILES applies to the sum of all inputs. 
This means is, on a four input system, any given limit will be split equally among four inputs.  
e.g. a limit of 400W set, HOYMILES will expect 100W from each of the four inputs. So, at night only two inputs are connected to the battery thus, 2x100W=200W are delivered while set limit is 400W.

The limit is then probably adjust itself and gradually/possibly(?) might still somehow get there, but honestly, we would strongly advise against it. 

Keep in mind, above applies if you connect the two panels to one MPPT, and the battery to the other MPTT (HM-1500 has two MPTTs each handling two inputs).


***

