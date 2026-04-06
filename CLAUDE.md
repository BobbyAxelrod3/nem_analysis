# NEM Energy Market Analysis -- Python Portfolio

## About this project
This is a Python data analysis portfolio built to demonstrate empirical 
understanding of Australian NEM (National Electricity Market) dynamics.
The analyst is Matty, a connections manager at TasNetworks with deep 
knowledge of NEM regulation, Tasmanian infrastructure (Basslink, Marinus 
Link, FCSPS, NCSPS), and market structure. He is learning Python as a tool 
for energy market analysis, not as a software development skill.

## Purpose
Each script investigates a real, substantively interesting NEM question 
using NEMOSIS data. The output is a public GitHub portfolio. All code should 
be clean, commented, and readable by someone without prior context.

## Data tool
NEMOSIS (NEM Open-source Information Service) -- a Python package for 
downloading historical AEMO (Australian Energy Market Operator) dispatch data.
Primary tables used: DISPATCHPRICE, DISPATCH_UNIT_SCADA, interconnector flow tables.

## Project structure
/data/         -- raw NEMOSIS cache (gitignored, large files)
/outputs/      -- saved figures and analysis outputs
/scripts/      -- one script per analytical question

## Standards
- Every script has a docstring explaining the question it investigates
- All figures are saved to /outputs/ with descriptive filenames
- Inline comments explain what each meaningful block of code does
- Variable names are descriptive, not abbreviated

## Current module
Module 1: Environment setup and codebase foundations