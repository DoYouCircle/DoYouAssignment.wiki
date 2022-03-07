# About

This application will be used to keep track of your (weekly) repeating assigmnents.

# Structure

* CLASS: Class/Category containing multiple assigmnents
  * ID: unique ID
  * NAME: readable name of the class
  * DESCRIPTION: readable description of the class
  * [*Category/Tags: this could be used to group classes or filter for specific types*]
  * ASSIGNMENTS: a list of all assigmnents related to this class
    * ID: unique ID
    * NAME: readable name of the assigmnent
    * DESCRIPTION: readable description of the assigmnent
    * [*Category/Tags: this could be used to group assignments or filter for specific types*]
    * WEEKS: number of weeks with assigments
    * [*FirstDue: would be the date of the first assigment - usage depends on how we implement it*]
    * GOAL: this is a bit tricky because there are multiple conditions that have to be fullfilled
      * POINTSREACHED: there is a number of points to reach
      * PERCENTAGEREACHED: there is a percentage of points from all assignments to reach
        * HALFHALF: there is a percentage of points from both halfs of assignments to reach
    * POINTS: everything related to the feedback
      * REACHED: points given
      * MAX: maximum of points reachable
      * PERCENTAGE: percentage of reached points
    * TASKS: a list of all tasks related to this assigment
      * ID: unique ID
      * NAME: readable name of the task
      * DUE: the date where the task is due
      * Submitted: bool - if the task is submitted
      * POINTS: everything related to the feedback
        * REACHED: points given
        * MAX: maximum of points reachable
        * PERCENTAGE: percentage of reached points

## Tables

### Course

### Assigment Group

### Assigment

### Conditions

# Features

## Release

* save and load data to a proper table (c# sql)
* create classes/assigments/tasks easily
* automatically generate the relevant data and save it to a databank
* save & load your progress
* simplistic UI

## Future

* integration with Habitica: automatically create weekly ToDos for your assignments
* integration with (google) calendar: add your dues as a reminder/date
* integration with LMS: retrieve your ratings automatically
* integration with [Daily Dad Jokes](https://icanhazdadjoke.com/)

# Aesthetics

* 🔤Font: [I have to look up the one that I used for the logo]
* visuals: pixel art (you know what I mean)

# Conventions

* course: e.g. "Ex2"
  * assigment group: e.g. "Ex2: Leseauftrag"
    * assigment: e.g. "Übungsblatt 01"