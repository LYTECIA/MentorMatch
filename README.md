# MentorMatch (Personal Initiative – In Progress)

MentorMatch Matching is a personal initiative inspired by a need observed in the associative mentoring process.

This project aims to design a web platform that supports the matching process between volunteers and young beneficiaries through a recommendation system based on a compatibility score.

## Context and Motivation

Through my experience in the nonprofit sector, I observed that the process of matching volunteers with young beneficiaries is mainly handled manually.

This can create delays between a volunteer’s registration and their first meeting with a mentee.

This project is a personal exploration of how a structured recommendation system could help optimize this process while still keeping a final human validation step.

## Identified Problems

1. A matching process that is mostly manual and time-consuming.
2. Partial use of compatibility data (interests, availability, etc.).
3. Risk of forming poorly matched pairs, which may impact the quality of the mentoring experience.
4. Delays in the process during periods of high volunteer recruitment.

## Proposed Solution

Design of a web application structured using an MVC architecture that allows:

- Centralizing and organizing volunteer and mentee profile data in a relational database.
- Computing a compatibility score using a weighted algorithm based on several criteria.
- Generating a ranked list of the most compatible profiles (Top N).
- Providing a decision-support tool to help staff validate mentor-mentee matches.

## Main Matching Criteria

- Geographic proximity (priority criterion)
- Shared interests
- Availability compatibility
- Preferred age range
- Spoken languages

## Technical Objectives

- Implement a clear and maintainable MVC architecture.
- Design and model a relational database suited to the problem.
- Develop a compatibility scoring algorithm based on a weighted system.
- Prototype a recommendation system capable of ranking profiles by score.

## Planned Features

- Creation of volunteer and mentee profiles through separate forms
- Compatibility score calculation between volunteers and mentees
- Automatic recommendation of the most compatible volunteers (Top N)
- Detailed display of compatible profiles
- Final validation of mentor-mentee pairs by staff members
- Management of volunteer and mentee profiles (create, update, view)

## Planned Technologies

- HTML / CSS
- JavaScript
- PHP
- MySQL
- Git / GitHub

## Architecture

- MVC architecture
- Single entry point via `index.php`
- Clear separation of responsibilities

## Project Status

Project currently in its early development stage.  
The architectural structure has been set up.  
Development will progress incrementally.
