iDFlakies provides a collection of flaky tests and an infrastructure for their detection, analysis, and classification. This purpose of this wiki is to provide basic documentation of iDFlakies's usage and its structure for modifications and extensions. This is work in progress.

# Basic usage

## Paper result data set

The research paper describing iDFlakies in detail and all data collected for the work described in the paper can be found on the project's [Google site](https://sites.google.com/view/flakytestdataset/home).

## Paper result replication

The easiest way to replicate the results from the paper is to clone the iDFlakies github repository and run 
`create_and_run_dockers.sh`
from the scripts/docker subdirectory. The command line arguments for the script are:
* a CSV file containing tuples of github repositories and commit hashes to checkout (can be obtained from the project's [Google site](https://sites.google.com/view/flakytestdataset/home))
* the number of consecutive rounds for which iDFlakies shall run the test suite without detecting new flaky test
* a run time limit in seconds after which iDFlakies terminates execution
* (optional) a script to run iDFlakies. For paper result replication, this should be omitted.
Both the number of consecutive rounds without new detections and the run time limit bound the execution time for iDFlakies and iDFlakies terminates when either of these conditions is met.

## Running other projects

# Customizing test executions with built-in options

## Adjusting the way baseline results are generated and used

## Adjusting the test execution order

## Adjusting the number of test iterations

# Changing iDFlakies's implementation

## Overview of iDFlakies's components

## Integration of changes