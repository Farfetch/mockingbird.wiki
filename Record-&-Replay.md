## Record & Replay

1. <a href="#overview">Overview</a>
1. <a href="#howto">How to</a>
1. <a href="#replaypop">Replay & Pop</a>
1. <a href="#import">Import external record</a>

<a name='overview'/>

## Overview

Every transaction captured by mockingbird can be easily recorded as a new mock set, so can be used later or shared.

All records are saved automatically on the `record` folder with current date-time, and all data are saved as json files so can be easily modified.

<a name='howto'/>

## How To

### Saving a new record

[[images/record_saving.png]]

1. Go to `Capture` screen
1. Start capturing something
1. Tap `Save Record` and confirm the dialog.
1. Done!

### Replaying a recordset

[[images/record_replay.png]]

1. Go to `Record` screen
1. Select any recorded set
1. Done!

<a name='replaypop'/>

## Replay & Pop

[[images/record_replaypop.png]]

A recordset is saved following the same order as it was requested, so whenever it's important to replay those transactions in the same order, you should enable `Replay & Pop` button. This feature guarantees not only the ordering, but that each transaction returns only once.

<a name='import'/>

## Import external record

1. Go to `Settings` screen
1. Tap on `Open Data Folder`
1. Open the `record` folder
1. Copy new folder with recordset (ex. /record/folder_test)
1. Go to `Record` screen
1. Tap on `Options > refresh screen` or restart mockingbird
1. Done!