### Scaling up and more precise food distribution.

We control the distribution of the food mixture using [12V water solenoid valves ](https://www.amazon.com/DIGITEN-Solenoid-Connect-normally-Closed/dp/B016MP1HX0/ref=sr_1_1?keywords=arduino+valve&qid=1573606841&sr=8-1&th=1) upstream of each tank to deliver a precise amount of food into each tank. The software allows the user to control the individual valve upstream of a specific tank during the food distribution, therefore controlling food quantity. 

The feeding procedure is as follows: a user specified amount of food proportional to the numbers of fish per tank is dropped, then the valve upstream for a given tank is opened, and finally the associated pump is turned on flowing a mix of water and food into the tank.

Importantly, in this version of ZAF+, each tank requires its own [12V water solenoid valves](https://www.amazon.com/DIGITEN-Solenoid-Connect-normally-Closed/dp/B016MP1HX0/ref=sr_1_1?keywords=arduino+valve&qid=1573606841&sr=8-1&th=1). In our case we wanted to provide food for 30 tanks, therefore we needed 30 water solenoid valves (food grade). We also decided to upgrade the pumps (compared to ZAF design), with [diaphragm self priming pump ](https://www.amazon.com/bayite-Diaphragm-Priming-Pressure-Adjustable/dp/B074MZYS37/ref=pd_sbs_263_1/132-9966127-4532907?_encoding=UTF8&pd_rd_i=B074MZYS37&pd_rd_r=fd96d98c-8e66-4b9c-8601-93c0296c0b9b&pd_rd_w=bPkjs&pd_rd_wg=Bi9do&pf_rd_p=ed1e2146-ecfe-435e-b3b5-d79fa072fd58&pf_rd_r=SMMAAEY666Y1MK062TWT&psc=1&refRID=SMMAAEY666Y1MK062TWT) with a flow up to 4.5L/mn. One pump is needed to bring the water to the system and another pump for food delivery. To avoid water flowing in reverse, we added [check valves](https://www.amazon.com/dp/B083Z5GZYR/ref=sspa_dk_detail_3?pd_rd_i=B081YYV34K&pd_rd_r=7e8bc036-b170-45cb-a833-7a63f9c4c753&pd_rd_w=XcAVP&pd_rd_wg=PupAX&pf_rd_p=48d372c1-f7e1-4b8b-9d02-4bd86f5158c5&pf_rd_r=8YTMWAHM9ADAYYBJ7VCT&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyMlBBWFhJQU4wNlJWJmVuY3J5cHRlZElkPUEwNzIxOTE3MjdPNU81Nkg2MVlHNiZlbmNyeXB0ZWRBZElkPUEwMzk5NDE3OUJSNFhPMk5CWEo1JndpZGdldE5hbWU9c3BfZGV0YWlsJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ&th=1) upstream and downstream of the pumps.

![](https://user-images.githubusercontent.com/45827938/132420053-9b18e5ed-2232-402e-ad64-dac18d958a30.png)

* Schematic representation of the pumps and valves assembly in the food preparation and valves and tubing [frames](https://github.com/royerlab/ZAF/wiki/ZAF-Plus-Frame) respectively. 

![](https://user-images.githubusercontent.com/45827938/132420154-ad730136-9f9c-4d7e-92a7-d42ad512b8c9.png)

* A&B. Mounting of the pumps on the frame

![](https://user-images.githubusercontent.com/45827938/132420126-1245eb35-39c5-48ee-a353-f5f16725f9f5.png)

* C. Valves mounted in series of 5 on rows
* D. Fixation of an individual valve on a drilled Makerbeam 200mm

Note: Readers who would like replicate ZAF might have hard time finding the exactly same brand and model pumps and valves we've used. Readers can use different brand/model pumps and valves with same technical specifications with what we've have used. We've chosen to use pretty generic pumps and valves, hence, it should be easy to find replacements if needed.