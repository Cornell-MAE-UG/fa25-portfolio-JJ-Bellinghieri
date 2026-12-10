---
layout: project
title: Torque Wrench Design
description: Class project to design a Torque Wrench
technologies: [Ansys Mechanical, Fusion 360]
image: /assets/images/Torque Wrench Initial CAD.png
order: 3
---
### Project Description 
This was a class project completed for MAE 3270 Mechanics of Engineering Materials to design and analyze a torque wrench. The wrench had to be rated for 600 lbf and to meet requirements for brittle, fracture and fatigue failure.
{: .indent}
---


### Table of Contents

[Baseline Design:](#baseline-design)

[Improved Design:](#improved-design)

[Reflection:](#reflection)

---
# Baseline Design

##  Results

### Hand Calculations

**Maximum Normal Stress**

- Maximum normal stress: 35.556 Ksi

**Load Point Deflection**

- Load point deflection: 0.4214 in
- Hand calculation:

![MatLab Code]({{ "/assets/images/TorqueWrenchMatlab.png" | relative_url }}){: .inline-image-c style="width: 600px"}
<br>
![MatLab Code]({{ "/assets/images/TorqueWrenchMatlabInitialResults.png" | relative_url }}){: .inline-image-c style="width: 600px"}

### FEM Results

**Maximum Normal Stress**

- Maximum normal stress: 85.238 Ksi
- Location of maximum stress: At the base of the drive

![Initial Geometry Deflection]({{ "/assets/images/Torqure Wrench Normal Stress Initial Geo.png" | relative_url }}){: .inline-image-c style="width: 600px"}
<br>
<br>

- Maximum normal stress along handle: 34.414 Ksi
- Location of maximum stress: 0.47761 inches from drive

![Initial Geometry Deflection along path]({{ "/assets/images/Torqure Wrench Normal Stress Initial Geo path.png" | relative_url }}){: .inline-image-c style="width: 600px"}
<br>
<br>
**Load Point Deflection**

- Load point deflection: 0.46711 in

![Initial Geo Deflection]({{ "/assets/images/Torque wrench Initial Geo Deflection.png" | relative_url }}){: .inline-image-c style="width: 600px"}


## Questions

### 1. Comparison of Maximum Normal Stresses

How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM calculation predicts higher stresses than the hand calculations. This makes sense since the hand calculations ignore the geometry of drive and since displacement not stress is the primary unkown.
{: .indent}

### 2. Comparison of Displacements

How do the FEM and hand calculated displacements compare? If they differ, why?

The FEM calculation predicts higher displacement than the hand calculations as well. The diffrence is much closer which makes sense since displacement is the primary unkown.
{: .indent}


---

# Improved Design

## Results

### Improved CAD Model

![Final CAD Geometry]({{ "/assets/images/Torque Wrench Final CAD.png" | relative_url }}){: .inline-image-c style="width: 600px"}

**Key Dimensions:**

| Dimension | Value&ensp; | Units |
|---|---|---|
| Overall Length | 24 | inches |
| Length handle | 23 | inches |
| Handle Width | 0.47 | inches |
| Handle Thickness&ensp; |  0.6| inches |


### Material Selection

**Selected Material:** High Alloy Steel, Kolvar, Anealed

**Relevant Mechanical Properties:**

| Property | Value | Units |
|---|---|---|
| Young's Modulus | 19.6-20.5 | 10^6 psi |
| Yield Strength | 50-59.5 | ksi |
| Density | 0.301-0.304&ensp; | lbs/in^3 |
| Poisson's Ratio | 0.312-0.322 |   |
| Fracture Toughness | 279-338 | ksi*in^0.5 |
| Fatigue Strength for 10^5 cycles&ensp; | 45.2-65.6 | ksi |

**Material Description and Justification:**

My material is easily machinable and is both corrosive resistant and recyclable which were all requirements for any chosen material. It also has a very high fracture toughness which was the primary mode of failure in the previous design. The material is also cheap enough that a manufacturer would be able to produce the wrench and profit.

### Hand Calculation Results
![Final Hand Calc Results]({{ "/assets/images/Torque Final Hand Calc.png" | relative_url }}){: .inline-image-c style="width: 300px"}
<br>

Results are from the same code as the initial Hand calculations with new dimensions and material properties.
### FEM Loads and Boundary Conditions

![Ansys Boundary Conditions]({{ "/assets/images/Torque Final Bcs.png" | relative_url }}){: .inline-image-c style="width: 600px"}

**Applied Loads:**

The load is fully applied at the end of the torque wrench's handle. It has a magnitude of 600/23 which gives a force of 26.0867 lbf in the x direction.

**Boundary Conditions:**

A zero displacement condition is set to all 8 of the drives faces.

### FEM Results Summary

![Final Geometry Deformation]({{ "/assets/images/Total Deformation Torque Wrench Final Geometry.png" | relative_url }}){: .inline-image-c style="width: 600px"}
<br>
<br>
![Final Geometry Normal Stress]({{ "/assets/images/Torqure Wrench Normal Stress Final Geo.png" | relative_url }}){: .inline-image-c style="width: 600px"}
<br>
<br>
![Final Geometry Normal Stress along handle]({{ "/assets/images/Torqure Wrench Normal Stress Final Geo path.png" | relative_url }}){: .inline-image-c style="width: 600px"}
<br>

| Result | Value | Units |
|---|---|---|
| Maximum Normal Stress&ensp; | 67.025 | ksi |
| Load Point Deflection | 1.1221 | in |

**Results Discussion:**

The FEA and hand calculations match very well except at the base of the drive where there exists a stress concentration. The weakest area of my design is probably under normal loading due to this stress concentration so in a future iteration I would look for a material with a higher yield strength and sacrafice fracture toughness.

### Weight, Cost, and Material Characteristics

**Weight:** 2.0684 lb

**Estimated Cost:** $17.26 USD

---

## Reflection

This design would clearly be just a first step. Many other factors would need to be considered in the development of a product intended for manufacturing and sale.

### 1. Environmental, Economic, Safety, and Aesthetic Factors

What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

If I was planing to sell this design I would make it more ergonomic by giving the user a better place to grip it and would likley consider looking for a cheaper material since that would probably be the easiest spot to reduce costs provided the design requirements are still met.

### 2. Additional Information, Knowledge, and Skills

What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

I Would need to get better on a CNC machine to manufacture this wrench. I would also like to actually run tests to see that it meets the required metrics. I would also like to check my mesh quality and verify my design before comiting to testing a physical prototype.

### 3. Acquiring Knowledge and Skills

Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

I would go to the MLS to see if I could learn the required machining skills. I would also consider taking MAE 4700 and talking to proffesor Bhaskaran about my ANSYS simulation.

### 4. Lifelong Learning in Engineering

As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

I think life long learning is essential as an engineer since you can't possibly be an expert in every field so when you are presented with challanges outside your expertise you must go and take the time to learn about the challenge if you wish to have a good solution. Many companies offer oppurtunities for engineers to continue their education which I plan to take I would also like to do an MEng at Cornell and keep exploring my intrest areas outside engineering in my free time.
