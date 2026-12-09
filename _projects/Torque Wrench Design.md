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
- Hand calculation:

**Load Point Deflection**

- Load point deflection: 0.4214 in
- Hand calculation:

[Matlab code]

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

[Insert CAD model images here.]

**Key Dimensions:**

| Dimension | Value | Units |
|---|---|---|
| Overall Length | [Value] | [Units] |
| Handle Width | [Value] | [Units] |
| Handle Thickness | [Value] | [Units] |
| Head Dimensions | [Value] | [Units] |
| Other | [Value] | [Units] |

### Material Selection

**Selected Material:** [Insert material]

**Relevant Mechanical Properties:**

| Property | Value | Units |
|---|---|---|
| Young's Modulus | [Value] | [Units] |
| Yield Strength | [Value] | [Units] |
| Ultimate Tensile Strength | [Value] | [Units] |
| Density | [Value] | [Units] |
| Poisson's Ratio | [Value] | [Units] |

**Material Description and Justification:**

[Describe the selected material and explain why it is appropriate for your design.]

### FEM Loads and Boundary Conditions

[Insert diagram or screenshot showing how loads and boundary conditions were applied to your FEM model.]

**Applied Loads:**

[Describe the magnitude, direction, and location of applied loads.]

**Boundary Conditions:**

[Describe the constraints and supports applied to the model.]

### FEM Maximum Normal Stress

[Insert FEM contour plot showing maximum normal stress.]

- Maximum normal stress: [Insert value]
- Location of maximum stress: [Insert location]

### FEM Results Summary

| Result | Value | Units |
|---|---|---|
| Maximum Normal Stress | [Value] | [Units] |
| Load Point Deflection | [Value] | [Units] |

**Results Discussion:**

[Summarize the FEM results and discuss the performance of your design.]

### Weight, Cost, and Material Characteristics

**Weight:** [Insert value] lb

**Estimated Cost:** $[Insert value] USD

| Characteristic | Assessment | Explanation |
|---|---|---|
| Recyclability | [Insert assessment] | [Explain] |
| Machinability | [Insert assessment] | [Explain] |
| Corrosion Resistance | [Insert assessment] | [Explain] |

---

## Reflection

This design would clearly be just a first step. Many other factors would need to be considered in the development of a product intended for manufacturing and sale.

### 1. Environmental, Economic, Safety, and Aesthetic Factors

What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

[Write a few lines addressing environmental considerations, manufacturing costs, user safety, ergonomics, appearance, and other relevant factors.]

### 2. Additional Information, Knowledge, and Skills

What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

[Discuss the additional engineering knowledge, manufacturing processes, design considerations, and business knowledge you would need.]

### 3. Acquiring Knowledge and Skills

Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

[Discuss resources such as textbooks, technical manuals, engineering standards, industry professionals, manufacturers, mentors, training programs, and hands-on experience.]

### 4. Lifelong Learning in Engineering

As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

[Reflect on the importance of continuous learning, adapting to new technologies, improving technical skills, and developing professionally throughout your engineering career.]

