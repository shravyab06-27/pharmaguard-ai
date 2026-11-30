# PharmaGuard

A Python / FastAPI project focused on pharmaceutical and genetic-variant information using VCF data.

## Project overview
The project works with Variant Call Format (VCF) input as part of a genetic-variant analysis workflow. The precise analysis rules and outputs should be confirmed against the original application before being treated as validated functionality.

## Technology
- Python
- FastAPI
- VCF processing with the `cyvcf2` ecosystem

## Setup notes
Use a supported Python environment and install dependencies from the project's dependency file once it is available. The original development environment encountered a compatibility issue around VCF-library installation on Python 3.13; verify the supported Python version rather than assuming the latest interpreter is compatible.

## Responsible use
This is an educational software project, not a clinical decision-support system. Do not use its output for diagnosis, treatment, or medication decisions. Do not commit real patient or identifiable genetic data; use synthetic examples.

## Current repository status
This repository currently contains only a minimal README. The full application source, tests, API routes, sample synthetic VCF, and reproducible setup guide still need to be recovered or recreated and verified.
