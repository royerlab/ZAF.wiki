
### Electrical safety box

To avoid any water splashing on to the electronics, which can induce malfunction and/or electrical hazards, all of the core electronic components should be placed inside of a [waterproof safety box](https://www.amazon.com/gp/product/B07KW1W5NP/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). We placed all the ZAF+ electronics in the safety box, with the exception of the Raspberry Pi microcomputer and the screen which can be placed far from the water because the only link between that module and the rest of ZAF+ is a USB cable. To ensure safe and easy connections with the external components (i.e valves, pumps etc...), we connected the main electronic components with electrical screw-terminals outside of the safety box. For example, all the downstream connections from the 16 Module Relays are connected to the valves through [screw-terminals ](https://www.amazon.com/15pcs-Sets-Terminal-Block-Pre-Insulated/dp/B07CLX1VW5/ref=sr_1_17?keywords=arduino%252Bjumper%252Bstrip&qid=1573673431&sr=8-17&th=1)located outside of the box, and which are attached to ZAF+ frame in the [valve and tubing compartment](https://github.com/royerlab/ZAF/wiki/ZAF-Plus-Frame). Similarly, the motor drivers are in the box and connected to a screw-terminal, allowing for easy pump connections without opening the electrical safety box. 


### ZAF+ requires many serial connections and proper wiring organisation.

As described in the main electronics [figure](https://github.com/royerlab/ZAF/wiki/ZAF-Plus-Electronics), there is a lot of wiring in ZAF+, mainly to connect the 16 module relays to the valve through the screw terminal. Therefore, good wiring hygiene is essential. We recommend that you use a [solder breadboard](https://www.sparkfun.com/products/12699) to connect and organise the connections from the 16 module relays to the valve terminals. 

![](https://user-images.githubusercontent.com/1870994/116160820-908f6d00-a6a7-11eb-835d-79b88f2e658a.png)
Picture showing the organisation of the electronic box and its different components. 


![](https://user-images.githubusercontent.com/45827938/106325226-55f47080-622f-11eb-9c98-680e076813ab.jpg)
Lateral view of the electronics box.


![](https://user-images.githubusercontent.com/45827938/106325239-5c82e800-622f-11eb-824c-a3e4f7151b16.jpg)
Zoom in view on the 16 module relays and the solder breadboard.


![](https://user-images.githubusercontent.com/45827938/106332014-c5bc2880-623a-11eb-9889-e40a694012b1.jpg)
View of the top panel of the box.


![](https://user-images.githubusercontent.com/45827938/106332152-13d12c00-623b-11eb-878b-8cedae753f56.jpg)
View of the valves screw terminal.

