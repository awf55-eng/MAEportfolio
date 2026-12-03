---
layout: project
title: Ithaca Bridge Analysis
description: Project for MAE2020
technologies:
  - Statics & Mechanics of Solids
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge-analysis/warren-truss-8.png
imagealt: Final Warren Truss Bridge Design
---

## Introduction

For a class, we were asked to compare different truss designs for a hypothetical pedestrian bridge across a narrow gorge. The bridge was required to support pedestrains safely while minimizing the amount of material used in its construction. 

## Design Requirements

The exact design specifications given were as follows:

| **Parameter**                           | **Design Specification**                | 
|:----------------------------------------|:----------------------------------------|
| Bridge span                             | 12m                                     |
| Truss height                            | 2.0-3.0m                                |
| Bridge width                            | 2.0m                                    |
| Maiximum vertical load                  | 12m                                     |
| Minimum factor of safety                | 2.0-3.0m                                |
| Maximum allowable vertical deflection   | 2.0m                                    |
| Support conditions                      | 2.0-3.0m                                |
| Structural configuration                | 2.0m                                    |

## Loading Conditions

- The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.
- The loading must be transferred symmetrically to the two longitudinal trusses.
- Include the self-weight of the truss members in your final design verification.


## Proposed Truss Geometry

<style>
.image-gallery {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 15px;
  margin: 20px 0;
}
.image-gallery a {
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.image-gallery a:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.image-gallery img {
  width: 100%;
  height: 180px;
  object-fit: contain;
  background: #fff;
  display: block;
}
.image-gallery span {
  display: block;
  padding: 8px;
  font-size: 0.85em;
  color: #333;
  text-align: center;
  background: #f9f9f9;
}
</style>

<div class="image-gallery">
  <a href="{{ '/assets/images/bridge-analysis/howe-truss-1.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/howe-truss-1.jpg' | relative_url }}" alt="Howe Truss Diagram">
    <span>Howe Truss Structural Layout</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/pratt-truss-1.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/pratt-truss-1.jpg' | relative_url }}" alt="Pratt Truss Diagram">
    <span>Pratt Truss Structural Layout</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-1.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-1.jpg' | relative_url }}" alt="Warren Truss Diagram">
    <span>Warren Truss Structural Layout</span>
  </a>
</div>
 
Generally, the 3 classic, simple truss designs to try are the Howe truss, Pratt truss, and Warren truss designs. In the above images, I decided to make the the bottom of the bridge have a length of 12m and the height of the bridge have a length of 2m. This makes isosceles triangles span the length of each bridge design.

## Free Body Diagrams

Given the bridge is meant to have 2 longitudinal trusses, this means that the 30kN load is distributed across each longitudinal truss. Therefore, when converting this 3D problem into a 2D problem with a singular truss, there is effectively a 15kN load distributed across the top surface. Given the truss is 12m in length, this means that there is a 1.25kN/m uniform load across the truss. 

Pictured are the Free Body Diagrams of each truss.

<style>
.image-gallery {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 15px;
  margin: 20px 0;
}
.image-gallery a {
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.image-gallery a:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.image-gallery img {
  width: 100%;
  height: 180px;
  object-fit: contain;
  background: #fff;
  display: block;
}
.image-gallery span {
  display: block;
  padding: 8px;
  font-size: 0.85em;
  color: #333;
  text-align: center;
  background: #f9f9f9;
}
</style>

<div class="image-gallery">
  <a href="{{ '/assets/images/bridge-analysis/howe-truss-2.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/howe-truss-2.jpg' | relative_url }}" alt="Howe Truss Diagram">
    <span>Howe Truss Free Body Diagram</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/pratt-truss-2.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/pratt-truss-2.jpg' | relative_url }}" alt="Pratt Truss Diagram">
    <span>Pratt Truss Free Body Diagram</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-2.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-2.jpg' | relative_url }}" alt="Warren Truss Diagram">
    <span>Warren Truss Free Body Diagram</span>
  </a>
</div>
 
Calculating for the reaction forces, (which are the same for all 3 trusses), the x component of the left reaction force is 0 as there are no other forces in the x direction. Due to symmetry, the y component of the left reaction force equals the y component of the right reaction force which must balance with the distributed 15kN load. Therefore R<sub>left, y</sub> = R<sub>right, y</sub> = 7.5kN. 

## Full Member-Force Analysis

Next, the force in each member must be calculated. Due to symmetry, some shortcuts can be made such as calculating the left half of the bridge to then mirror to the right half of the bridge. 

Calculation working is shown below:
<style>
.image-gallery {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 15px;
  margin: 20px 0;
}
.image-gallery a {
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.image-gallery a:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.image-gallery img {
  width: 100%;
  height: 180px;
  object-fit: contain;
  background: #fff;
  display: block;
}
.image-gallery span {
  display: block;
  padding: 8px;
  font-size: 0.85em;
  color: #333;
  text-align: center;
  background: #f9f9f9;
}
</style>

<div class="image-gallery">
  <a href="{{ '/assets/images/bridge-analysis/howe-truss-3.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/howe-truss-3.jpg' | relative_url }}" alt="Howe Truss Diagram">
    <span>Howe Truss Member Force Working</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/pratt-truss-3.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/pratt-truss-3.jpg' | relative_url }}" alt="Pratt Truss Diagram">
    <span>Pratt Truss Member Force Working</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-3.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-3.jpg' | relative_url }}" alt="Warren Truss Diagram">
    <span>Warren Truss Member Force Working</span>
  </a>
</div>

This leads to the final values for each member as shown below:

<div class="image-gallery">
  <a href="{{ '/assets/images/bridge-analysis/howe-truss-4.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/howe-truss-4.jpg' | relative_url }}" alt="Howe Truss Diagram">
    <span>Howe Truss Member Force Values Labeled</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/pratt-truss-4.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/pratt-truss-4.jpg' | relative_url }}" alt="Pratt Truss Diagram">
    <span>Pratt Truss Member Force Values Labeled</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-4.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-4.jpg' | relative_url }}" alt="Warren Truss Diagram">
    <span>Warren Truss Member Force Values Labeled</span>
  </a>
</div>

For visualization, positive, tensile internal member forces are labeled in red, while negative, compressive internal member forces are labeled in blue. All values are in kN. 

## Deflection of Bridge Nodes

Given the symmetry of the bridge and the applied load, the greatest possible deflection will occur at the center of the bridge, (the bottom middle node for the Howe and Pratt trusses, and the top middle node for the Warren truss). To calculate the deflection, the following formula will be used: 

<div style="font-family: Georgia, serif; font-size: 1.25rem; display: inline-flex; align-items: center; gap: 0.4rem;">
  <span>&Delta; = &Sigma;</span>
  <span style="display: inline-flex; flex-direction: column; align-items: center; text-align: center;">
    <span style="border-bottom: 1.5px solid currentColor; padding: 0 0.3rem;">
      <i>F</i> &middot; <i>u</i> &middot; <i>L</i>
    </span>
    <span style="padding: 0 0.3rem;">
      <i>E</i> &middot; <i>A</i>
    </span>
  </span>
</div>

F is the internal force in each member, u is the force due to a virtual load of an assumed 1kN applied to the bridge at the key node, L is length, E is the elastic modulus, and A is the area of the cross section of the beams used. 

First, the deflection for each bridge will be calculated in terms of E and A. To determine this, u must be calculated for each member of the bridge. The working for deflection and u are shown below. 

<div class="image-gallery">
  <a href="{{ '/assets/images/bridge-analysis/howe-truss-5.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/howe-truss-5.jpg' | relative_url }}" alt="Howe truss diagram">
    <span>Howe Truss Member Force Values Labeled</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/pratt-truss-5.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/pratt-truss-5.jpg' | relative_url }}" alt="Pratt truss diagram">
    <span>Pratt Truss Member Force Values Labeled</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-5.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-5.jpg' | relative_url }}" alt="Warren truss diagram">
    <span>Warren Truss Member Force Values Labeled</span>
  </a>
</div>

All the u values in the charts are in kN. 

Based on the calculated formulas for deflection as a function of E and A, the warren bridge is the stiffest, followed by the pratt truss, and with the howe truss being the least stiff design. 

## Material and Weight Calculations

The next step is to identify limiting factors. According to the project's instructions, the maximum allowed deflection is 25mm and the minimum factor of safety for the design is 2.0. However, the expectation is that the mass of the bridge's members are to be included in the final design's calculations. Therefore, in this initial step, the limitations will be changed to a maximum deflection of 20mm and a factor of safety of 2.4, to provide a 20% margin on both factors. 

The following tables were written and computed in an excel spreadsheet. The reference tables take values solved from earlier, the statics textbook, and the internet for timber σy. (Note the timber σy value used is a conservative value) The values for area and weight were then calculated from the reference values against each limiting factor. 

<h3>Material Properties</h3>
<table>
  <thead>
    <tr>
      <th>Material</th>
      <th>E (Pa)</th>
      <th>&rho; (kg/m&sup3;)</th>
      <th>&sigma;<sub>y</sub> (Pa)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Aluminium 6061-T6</strong></td>
      <td>7.000e10</td>
      <td>2.710e03</td>
      <td>2.400e08</td>
    </tr>
    <tr>
      <td><strong>Steel ASTM-A709 Grade 345</strong></td>
      <td>2.000e11</td>
      <td>7.860e03</td>
      <td>3.450e08</td>
    </tr>
    <tr>
      <td><strong>Timber, Douglas Fir</strong></td>
      <td>1.300e10</td>
      <td>4.700e02</td>
      <td>4.000e07</td>
    </tr>
  </tbody>
</table>

<h3>Truss Reference Parameters</h3>
<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Howe</th>
      <th>Pratt</th>
      <th>Warren</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Deflection(E, A) (km)</strong></td>
      <td>=261.14/EA</td>
      <td>=238.64/EA</td>
      <td>=216.57/EA</td>
    </tr>
    <tr>
      <td><strong>FOS(&sigma;<sub>y</sub>, A)</strong></td>
      <td colspan="3" style="text-align: center;">=&sigma;<sub>y</sub>A / F<sub>Max</sub></td>
    </tr>
    <tr>
      <td><strong>F<sub>max</sub> (kN)</strong></td>
      <td>11.25</td>
      <td>11.25</td>
      <td>10</td>
    </tr>
    <tr>
      <td><strong>L<sub>total</sub> (m)</strong></td>
      <td>46.97</td>
      <td>46.97</td>
      <td>36.97</td>
    </tr>
  </tbody>
</table>

<h3>Deflection Limiting Factor of 20mm</h3>
<table>
  <thead>
    <tr>
      <th>Material</th>
      <th>Howe</th>
      <th>Pratt</th>
      <th>Warren</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan="4" style="text-align: center; background-color: #f4f4f4;">Area (m&sup2;)</th>
    </tr>
    <tr>
      <td>Aluminium</td>
      <td>1.865e-04</td>
      <td>1.705e-04</td>
      <td>1.547e-04</td>
    </tr>
    <tr>
      <td>Steel</td>
      <td>6.529e-05</td>
      <td>5.966e-05</td>
      <td>5.414e-05</td>
    </tr>
    <tr>
      <td>Timber</td>
      <td>1.004e-03</td>
      <td>9.178e-04</td>
      <td>8.330e-04</td>
    </tr>
    <tr>
      <th colspan="4" style="text-align: center; background-color: #f4f4f4;">Weight (kg)</th>
    </tr>
    <tr>
      <td>Aluminium</td>
      <td>23.74</td>
      <td>21.70</td>
      <td>15.50</td>
    </tr>
    <tr>
      <td>Steel</td>
      <td>24.10</td>
      <td>22.03</td>
      <td>15.73</td>
    </tr>
    <tr>
      <td>Timber</td>
      <td>22.17</td>
      <td>20.26</td>
      <td>14.47</td>
    </tr>
  </tbody>
</table>

<h3>Factor of Safety Limiting Factor of 2.4</h3>
<table>
  <thead>
    <tr>
      <th>Material</th>
      <th>Howe</th>
      <th>Pratt</th>
      <th>Warren</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan="4" style="text-align: center; background-color: #f4f4f4;">Area (m&sup2;)</th>
    </tr>
    <tr>
      <td>Aluminium</td>
      <td>1.125e-04</td>
      <td>1.125e-04</td>
      <td>1.000e-04</td>
    </tr>
    <tr>
      <td>Steel</td>
      <td>7.826e-05</td>
      <td>7.826e-05</td>
      <td>6.957e-05</td>
    </tr>
    <tr>
      <td>Timber</td>
      <td>6.750e-04</td>
      <td>6.750e-04</td>
      <td>6.000e-04</td>
    </tr>
    <tr>
      <th colspan="4" style="text-align: center; background-color: #f4f4f4;">Weight (kg)</th>
    </tr>
    <tr>
      <td>Aluminium</td>
      <td>14.32</td>
      <td>14.32</td>
      <td>10.02</td>
    </tr>
    <tr>
      <td>Steel</td>
      <td>28.89</td>
      <td>28.89</td>
      <td>20.21</td>
    </tr>
    <tr>
      <td>Timber</td>
      <td>14.90</td>
      <td>14.90</td>
      <td>10.43</td>
    </tr>
  </tbody>
</table>

Based on the highest computed weight for each bridge type and material and limiting factor, the best material and bridge type is Timber for the Warren Truss (0.01447kg added). Apparently Steel for the Howe Truss is the worst option (0.02889 kg added).

## Final Design Verification

The cross section of the Warren Truss with Timber is 8.330(10<sup>&minus;4</sup>) m<sup>2</sup> according to the Deflection Limiting Factor of 20mm table. If the best material had been a metal, the recommendation would have been to use hollowed rectangular beams. However, given that wood behave very differently, and the estimate for its yield strength is based on a solid wooden beam, the recommendation is to use a solid rectangular beam. Taking that cross section area, and solving for the side length yields 28.862mm, which is used for the final design render. 

Solving for the additional forces applied by the weight of the timber is done by multiplying the length (of each member) by area by density by acceleration due to gravity. This represents the force applied at the center of each member, which is then divided in half and applied at each pin. This leads to a new free body diagram and all of the subsequent calculations. 

<style>
.image-gallery-2 {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 15px;
  margin: 20px 0;
}
.image-gallery-2 a {
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.image-gallery-2 a:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.image-gallery-2 img {
  width: 100%;
  height: 240px;
  object-fit: contain;
  background: #fff;
  display: block;
}
.image-gallery-2 span {
  display: block;
  padding: 8px;
  font-size: 0.85em;
  color: #333;
  text-align: center;
  background: #f9f9f9;
}
</style>

<div class="image-gallery-2">
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-6.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-6.jpg' | relative_url }}" alt="Warren Truss Diagram">
    <span>Warren Truss Revised Free Body Diagram</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/warren-truss-7.jpg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-7.jpg' | relative_url }}" alt="Warren Truss Diagram">
    <span>Warren Truss Member Force, Deflection, Factor of Safety</span>
  </a>
</div>

The final deflection for this bridge design is calculated at 20.28mm. The additional weight of the members barely increased the deflection of the bridge. The factor of safety for this bridge design is 3.286, which is to be expected as the limiting factor is the deflection of the bridge rather than the minimum factor of safety of 2. 

## Final Design 

With all design constraints met, the final design is drawn above. The truss utilizes the original dimensions presented for the warren truss. The cross section area of each beam is 8.330(10<sup>&minus;4</sup>) m<sup>2</sup>, made of a rectangular prism with 28.862mm sides, and the beams use the material Timber (Douglas Fir).

<style>
.single-model-card {
  max-width: 600px;
  margin: 20px auto;
}
.single-model-card a {
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.single-model-card a:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.single-model-card img {
  width: 100%;
  height: auto;
  max-height: 360px;
  object-fit: contain;
  background: #fff;
  display: block;
}
.single-model-card span {
  display: block;
  padding: 10px;
  font-size: 0.9em;
  color: #333;
  text-align: center;
  background: #f9f9f9;
}
</style>

<div class="single-model-card">
  <a href= '/assets/images/bridge-analysis/warren-truss-1.jpg' target="_blank" rel="noopener noreferrer">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-1.jpg' | relative_url }}" alt="Warren Truss 3D Model">
    <span>Warren Truss Final Drawing</span>
  </a>
</div>

For a CAD render of the design, see below. 

<style>
.single-model-card {
  max-width: 600px;
  margin: 20px auto;
}
.single-model-card a {
  display: block;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.single-model-card a:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.single-model-card img {
  width: 100%;
  height: auto;
  max-height: 360px;
  object-fit: contain;
  background: #fff;
  display: block;
}
.single-model-card span {
  display: block;
  padding: 10px;
  font-size: 0.9em;
  color: #333;
  text-align: center;
  background: #f9f9f9;
}
</style>

<div class="single-model-card">
  <a href="https://a360.co/4fcOqxZ" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/assets/images/bridge-analysis/warren-truss-8.png' | relative_url }}" alt="Warren Truss 3D Model">
    <span>Warren Truss 3D CAD Model (Click to View in Fusion 360)</span>
  </a>
</div>

Admittedly, a 20% margin on the limiting factors might have been excessive. However, the bridge is simply even more safe!







