# About

This application will be used to keep track of your (weekly) repeating assigmnents.

## Tables

### Course

e.g. "Ex2"

* ID: unique ID
* NAME: readable name of the class
* DESCRIPTION: readable description of the class
* SEMESTER
* SUBJECT

### Assigment Group

e.g. "Ex2: Leseauftrag"

* ID: unique ID
* NAME: readable name of the assigmnent
* DESCRIPTION: readable description of the assigmnent
* Category/Tags: this could be used to group assignments or filter for specific types

### Assigment

e.g. "Übungsblatt 01"

* ID: unique ID
* NAME: readable name of the task
* DUE: the date where the task is due
* Submitted: bool - if the task is submitted
* SCORE: points given
* MAX: maximum of points reachable

### Conditions

* NAME
* TYPE [0 - percentage threshold, 1 - absolute threshold, 2 - submit threshold, 3 - meyer rule]
* PROPERTY

## Features

### Release

* save and load data to a proper table [c# SQLite](https://docs.microsoft.com/de-de/dotnet/standard/data/sqlite/?tabs=netcore-cli)
* create classes/assigments/tasks easily
* automatically generate the relevant data and save it to a databank
* save & load your progress
* simplistic UI

### Future

* integration with Habitica: automatically create weekly ToDos for your assignments
* integration with (google) calendar: add your dues as a reminder/date
* integration with LMS: retrieve your ratings automatically
* integration with [Daily Dad Jokes](https://icanhazdadjoke.com/)

## Aesthetics

* 🔤Font: [I have to look up the one that I used for the logo]
* visuals: pixel art (you know what I mean)
