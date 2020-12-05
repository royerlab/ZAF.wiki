# Welcome to the ZAF wiki!

ZAF stands for 'Zebrafish Automatic Feeding', it is an easy to build robot that can automate fish feeding at your fish facility -- with minimal supervision. ZAF is an open access project with both hardware designs and software designs openly provided. We give all instructions for building ZAF leveraging only commercially available parts. ZAF is designed so as to be maximally accessible for non-experts in electronics, mechanics and robotics -- we avoided complex parts, 3D printing, advanced electronics and tried to keep the design simple.

_Merlin: before mentioning problems, please list the advantages of ZAF and why it is cool here._

ZAF comes in two version: first, there is the _original_ ZAF which is _very_ easy to build, but has some limitations (see below), ZAF+ addresses most shortcoming of ZAF-easy, has a more advanced design, but is also harder to build. ZAF+ has the key advantage that it can scale many more tanks, making it possible to potentially feed 60 tanks or even more. We give instructions for both versions because we believe that different fish facilities and different users will have different needs and skills.     

The main limitation of ZAF is that it lacks precise control of the amount of food. ZAF distributes the same homogenised mix of food and water to al tanks. If you have in a tank 12 fish and in another 6, with ZAF they will receive the same amount of food. `Also, ZAF-easy is more susceptible to tube clogging than ZAF+`. In practice we have used ZAF successfully in our facility and found it to be very beneficial. ZAF is builds upon the existing modules of ZAF but adds better flow control and food quantity regulation. With ZAF+ you can control the food quantity delivered to each tank individually!
 
So, after ZAF is you feel adventurous, we strongly recommend you to build ZAF+, a slightly more complex device, but offering more advance features.

You will find the details protocol to build your own ZAF and ZAF+. Both share a common design principles: ZAF+ is designed as an extension of ZAF. Thus, even though we present two independents manuals for both, they share some common modules such as the food mixing and the pumps modules.

The manuals for ZAF-easy and ZAF-next are divided in three main part 

* The hardware
* The electronics
* ZAF control software
![](https://user-images.githubusercontent.com/45827938/82408747-2004b880-9a21-11ea-914c-9518e047c057.png)