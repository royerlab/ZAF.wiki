### Electrical safety box

To avoid any water splash on the electronics that can induce malfunction and/or electric hazard, all the core electronic components are placed into a [waterproof safety box](https://www.amazon.com/gp/product/B07KW1W5NP/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). We placed all the ZAF+ electronics, expect the Raspberry Pi and the screen, in the safety case. To ensure safe and easy connections with the external components (i.e valves, pumps etc...), we connected the main electronic components with electrical screw-terminal outside of the safety box. For exemple, all the downstream connections from the 16 Module Relays are connected to the valves through [screw-terminal ](https://www.amazon.com/15pcs-Sets-Terminal-Block-Pre-Insulated/dp/B07CLX1VW5/ref=sr_1_17?keywords=arduino%252Bjumper%252Bstrip&qid=1573673431&sr=8-17&th=1)located outside of the box and attached to ZAF+ frame in the [valve and tubing compartment](https://github.com/royerlab/ZAF/wiki/ZAF-Plus-Frame). Similarly the motor drivers are in the box and connected to a screw-terminal, allowing easy connections of the pumps without opening box. 

### ZAF Plus is a lot of serial connections and wire organisations...

As described in the main electronics [figure ](https://github.com/royerlab/ZAF/wiki/ZAF-Plus-Electronics)diagram there is a lot of wiring in ZAF+, mainly to connect the 16 module relays to the valve through the screw terminal, therefore wiring organisation is essential. For exemple, we recommend you to use a [solder breadboard](https://www.sparkfun.com/products/12699) to connect and organising the connection from the 16 module relays to the valves terminal. 
![](https://user-images.githubusercontent.com/45827938/106206415-e326bf00-6174-11eb-8a02-83aefccc69a8.png)
Picture showing the organisation of the electronic box ans its different component. 

![](https://user-images.githubusercontent.com/45827938/106325226-55f47080-622f-11eb-9c98-680e076813ab.jpg)
Lateral view of the electronics box.
![](https://user-images.githubusercontent.com/45827938/106325239-5c82e800-622f-11eb-824c-a3e4f7151b16.jpg)
Zoom in view on the 16 module relay and the solder breadboard.
![](https://user-images.githubusercontent.com/45827938/106332014-c5bc2880-623a-11eb-9889-e40a694012b1.jpg)
View of the top panel of the box.
![](https://user-images.githubusercontent.com/45827938/106332152-13d12c00-623b-11eb-878b-8cedae753f56.jpg)
View of the valves screw terminal.