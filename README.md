# Parametric & Polar Curve Analysis of Motion Postures

## Overview
This project applies parametric calculus and polar coordinate analysis to study the geometric and rotational behavior of motion postures. Using Cartesian trajectory data, the analysis compares curvature, arc length, angular drift, and radial spread across multiple postures.

## Objectives
- Analyze motion trajectories using parametric derivatives
- Convert Cartesian paths into polar representations
- Compute arc length and polar area
- Compare rotational drift and curvature behavior across postures

## Data
- Four posture datasets containing Cartesian coordinates (X, Z)
- Precomputed first and second derivatives
- Each dataset represents a distinct motion posture

## Methods
- Parametric calculus: dy/dx, d²y/dx²
- Polar conversion: r, θ, ṙ, θ̇
- Arc length via discrete segment summation
- Polar area via trapezoidal integration
- Concavity analysis using curvature sign changes

## Key Findings
- Posture 7 exhibits the longest arc length and widest radial spread
- Posture 5 shows a distinct clockwise angular drift
- Postures 1 and 3 show counterclockwise or negligible rotation
- All postures display high concavity flip counts, indicating oscillatory motion

## Tools Used
Python, NumPy, Pandas, Matplotlib, Jupyter Notebook

## Author
Yuvi
Bachelor’s of Data Science
