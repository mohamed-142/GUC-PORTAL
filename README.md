# GUC Staff and HR Portal

A full-stack web portal for university staff: attendance, leave requests, salaries, and teaching schedules.

This was a university team project at the German University in Cairo (GUC).

## Features

- **HR:** manage staff members, faculties, departments, courses, and locations, update salaries, and view attendance and missing hours
- **Heads of department:** view staff and course coverage, and accept or reject leave and day-off requests
- **Course instructors and coordinators:** assign teaching slots and handle slot requests
- **All staff:** sign in and out, view their schedule, attendance, and profile, send requests, and get notified of the result
- JWT login, with different access for each role

## Tech

MongoDB, Express.js, React, Node.js (MERN)

## Project structure

| Folder | What it has |
| --- | --- |
| `Lab` | The REST API: routes, database models, and tests |
| `Frontend/myapp` | The React app |

The full list of API routes, with example requests and responses, is in [README.txt](README.txt).
The database design is in [UML.pdf](Lab/UML.pdf).
