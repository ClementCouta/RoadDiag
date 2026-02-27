# ROAD DIAG - MAIN TASKS PLAN

## Summary

1. [Presentation of the app](#1-presentation-of-the-app)
2. [Long term goals](#2-use-and-long-term-goals)
3. [Structure and stack](#3-structure-and-stack)
    1. [Backend](#31-backend)
    2. [Frontend](#32-frontend)


## 1. Presentation of the app

This project intends to facilitate road engineers to plan, organize and redact their diagnostics by regrouping useful tools and giving them whats needed to visualize all the data collected from the field and in the archive, and then modelize the different structures in order to decide the best options to reinforce or create new sections.

Engineering in this field is mostly based on measures reported on paper and then transcripted on excel sheets or word documents. Everything's dispersed on various documents, and the engineer usually has to draw and make drawings to synthetize. Having a tool that allows to regroup everything to instantly vizualize the project, and directly test and explore the technical solutions. Less time collecting and synthetizing, more time thinking and building.

Created by Clément COUTAREL : [See my LinkedIn] and [Github]

## 2. Long term goals

The project is to this date (26/02/2026) a prototype. a work in progress to explore whats could be a useful UI and the infrastructure needed to create the application. For a practical and ease of use. i decided to start with a web app, as its easier to start and test it. 

As part of a diagnosis includes data collection on the field, splitting some part into mobile apps to use with mobile devices could be a future improvement depending on the feedack. 
 

## 3. Structure and stack

### 3.1 Backend

Backend uses the Python language, as the app with manipulate quite a lot of data of different types. Python has the advantage of providing an extensive set of packages to manipulate and create diagrams with the information collected. 

Here is a list of the technologies used :
- Framework : FastAPI
- Database : Postgres 

### 3.2 Frontend

For the client, i chosed Angular. Its mostly a personal preference of use and philosophy about how the code is organized. React and Vue could be used as they are lighter and could speed the development, but Angular suits better my way of thinking and should scale better (if well maintained :) ).

Here the list of the tools used :

- Framework : Angular

