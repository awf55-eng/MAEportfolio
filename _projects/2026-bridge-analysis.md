---
layout: project
title: Ithaca Bridge Analysis
description: Project for MAE2020
technologies:
  - Statics & Mechanics of Solids
featured: false   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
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
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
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
  object-fit: cover;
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
  <a href="{{ '/assets/images/bridge-analysis/pratt-truss-1.png' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/pratt-truss-1.png' | relative_url }}" alt="Pratt truss diagram">
    <span>Pratt Truss Structural Layout</span>
  </a>
  <a href="{{ '/assets/images/bridge-analysis/howe-truss-1.png' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/bridge-analysis/howe-truss-1.png' | relative_url }}" alt="Howe truss diagram">
    <span>Howe Truss Structural Layout</span>
  </a>
</div>
 
Generally, the 2 classic, simple truss designs to try are the Pratt truss and Howe truss. In the above images, I decided to make the the bottom of the bridge have a length of 12m and the height of the bridge have a length of 2m. This makes isosceles triangles span the length of the bridge.

