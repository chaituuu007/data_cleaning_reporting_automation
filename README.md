# CloudSim Priority Scheduling Simulation

A Java-based cloud computing lab project demonstrating priority-based scheduling of CloudSim cloudlets.

> Note: The repository name is historical; the files currently describe a CloudSim priority-scheduling experiment, not a Python data-cleaning automation project.

## Objective

Simulate task scheduling in a cloud environment and observe how cloudlets are ordered according to priority.

## Requirements

- Java JDK 8 or later
- Eclipse IDE (or another Java IDE)
- CloudSim 3.0.3 library

## Run the experiment

1. Download or clone this repository.
2. Extract the supplied archive if you are using the packaged project.
3. Import the Java project into Eclipse.
4. Add the CloudSim library JARs to the project build path.
5. Run `PrioritySchedulingExample.java`.
6. Review the cloudlet execution order in the console.

The archive currently has the filename `Data_Cleaning_Reporting_Automation.zip.zip`; its extension is duplicated, so rename it locally to `Data_Cleaning_Reporting_Automation.zip` if your archive utility does not recognize it.

## Scheduling logic

The documented policy assigns higher priority to a higher Cloudlet ID and sorts tasks before submitting them to the broker.

## Example output

The README's recorded sample output lists cloudlet IDs in descending order: 4, 3, 2, 1, 0. Your output may vary if the source configuration is changed.

## Learning outcomes

- Introduction to cloud simulation with CloudSim
- Cloudlet and broker concepts
- Priority-based task ordering
- Running and observing Java cloud experiments

This is an academic demonstration, not a production cloud scheduler.
