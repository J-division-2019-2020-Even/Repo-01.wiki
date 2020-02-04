# Need statement:
 To develop an efficient and cheap machine for composting to increase the efficiency,uniformity in Composting pattern and to decrease  costs.

**1.1 Question and Answer**


| Sl No. | Question | Answer | Objective/Function/Constraint |
| ------ | -------- | ------ | ----------------------------- |
| 01. | Should the machine be automatic or manual? | It should be semi-automatic. | Objective |
| 02. | Should the machine be user friendly? | Yes | Objective |
| 03. | Will the input waste include dry or wet waste? | Dry waste | Objective |
| 04. | Machine should be fixed or portable? | Fixed | Objective |
| 05. | How much should the machine cost? | Rs. 5000 | Constraint |
| 06. | What should be the dimensions of the machine? |  (2x2x2) cubic feet| Constraint |
| 07. | Should there be an indication after the process is completed? |	Yes | Objective |
| 08. | Do you require a battery backup? | No | Objective |
| 09. | How much volume should it be able to contain? |  cubic feet| Objective |
| 10. | Will the machine be kept inside or outside the shelter?	| Outside | Objective |

**1.2 Basic Survey and requirements**

|   | Observations from survey | Requirements |
| - | ------------------------ | ------------ |
| 01. | Cost | The machine should be constructed with minimum budget |
| 02. | Dimension |2x2x2 cubic feet  |

**1.3 Identifying Client's Objectives**

| Sl No. | Objectives |
| ------ | ---------- |
| 01. | Machine should be semi-automatic. |
| 02. | Machine should be user friendly. |  
| 03. | Machine should take only dry waste as input. |
| 04. | Machine should be static. |

#  Problem definition version 1.1 :
 Design a semi automatic composting machine, which takes only dry waste as input, which is able to prepare compost and is static and user friendly. 


**1.4 Identify Constraints**

| Sl No. | Constraints |
| ------ | ----------- |
| 01. | Cost of the machine should be within Rs. 5000 |
| 02. | The dimensions of the machine should be within (2x2x2) cubic feet. |

# Problem Definition Version 1.2:
 Design a semi automatic composting machine, which takes only dry waste as input, which is able to prepare compost and is static and user friendly. It should have dimensions within (2x2x2) feet and should cost within Rs. 5000.


**1.5 Establish Functions**

| Sl No. | Functions |
| ------ | --------- |
| 01. | Cutting the waste materials. | 
| 02. | Provision to add soil. |
| 03. | Mixing the cut materials and soil. |
| 04. | There should be an indication after the process is completed. |
| 05. | Dispensing of compost. |

# Problem Definition Version 1.2:
 Design a semi automatic composting machine, which takes only dry waste as input, which is able to prepare compost and is static and user friendly. It should have dimensions within (2x2x2) feet and should cost within Rs. 5000.The machine should have provision to add the organic waste materials and soil. It should be able to cut the organic waste and mix it with the soil. It should give an indication after the process is completed and should be able to dispense the compost.



**# CONCEPTUAL DESIGN AND PRODUCT ARCHITECTURE**

**2.1 Establishing Functions**

| Sl No. | Functions |
| ------ | --------- |
| 01. | Provision for putting the waste materials. |
| 02. | Holding the waste materials. |
| 03. | Cutting the waste materials. | 
| 04. | Provision to add soil. |
| 05. | Mixing the cut materials and soil. |
| 06. | Removing the water content present. |
| 07. | Provision to give out the product. |

# Problem definition-
Design a semi-automatic Composting machine, which is able 
to do Composting process, it should be static and user-friendly.it should have provision to add soil and organic waste.and it should hold the organic waste and  cut the organic materials and mix the cut materials with soil. Machine must not exceed the volume of 5 cubic feet, budget to build should not exceed Rs. 5000 and it should work for 3 hours 
continuously. Machine should indicate the user after process is completed. 
 
**2.2 Function Tree**

![IMG_20200204_110112](https://user-images.githubusercontent.com/59859793/73716712-d4622380-473d-11ea-9535-8bea61ae4999.jpg)



**2.3 Function Clustering**

![PicsArt_02-03-10 04 23](https://user-images.githubusercontent.com/59859793/73672228-83691580-46d2-11ea-9d68-7126f8e0fe80.jpg)

_2.3.1 Sub Systems identified_
1. Cutting 
2. Storing
3. Interface unit

**2.4 Morphological Chart**

|   | Functions | Mean 1 | Mean 2 | Mean 3 | 
| - | --------- | ------ | ------ | ------ | 
| 1. | Cutting |  Rotating blades ![IMG_20200203_211619](https://user-images.githubusercontent.com/59859793/73667834-e8207200-46ca-11ea-97e2-c01843bb8e0d.jpg)| Rotating cylindrical wheels. ![IMG_20200203_211347](https://user-images.githubusercontent.com/59859793/73667827-e48ceb00-46ca-11ea-9948-0438a471922f.jpg) | Organic waste shredding machine. ![PicsArt_02-03-09 01 41](https://user-images.githubusercontent.com/59859793/73666328-a55d9a80-46c8-11ea-8c95-c527ebd588b3.jpg) |
| 2. | Mixing | Shaking chamber. ![PicsArt_02-03-09 26 46](https://user-images.githubusercontent.com/59859793/73669566-acd37280-46cd-11ea-94e8-6972fbe94830.jpg) | Manual ![IMG_20200203_212909](https://user-images.githubusercontent.com/59859793/73669826-253a3380-46ce-11ea-84e8-5a5b24e6db20.jpg) | Blades ![IMG_20200203_213038](https://user-images.githubusercontent.com/59859793/73669346-4c443580-46cd-11ea-8823-0703f2574f6f.jpg)|
| 3. | Removing the water content | Heating using heater.![IMG-20200203-WA0062](https://user-images.githubusercontent.com/59859793/73669696-e906d300-46cd-11ea-8a9e-df3a777c2b3b.jpg) | Drying under sun.![IMG_20200203_213335](https://user-images.githubusercontent.com/59859793/73669349-4e0df900-46cd-11ea-9153-be1d56ab2732.jpg) | Incandescent bulb. ![IMG_20200203_213555](https://user-images.githubusercontent.com/59859793/73669355-4f3f2600-46cd-11ea-9eb1-27d1e45e66f9.jpg) |
| 3. | Indication of completion of process | Lights | Beeping sound | Machine stops |

