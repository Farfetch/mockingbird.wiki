## Test & Data

1. <a href="#overview">Overview</a>
1. <a href="#test">Test</a>
1. <a href="#data">Data</a>

<a name='overview'/>

## Overview

Mockingbird focuses on helping teams to test easily, so to accomplish this, a mock can be described as simple 'data' and grouped together in a testset, representing a full test scenario.

> It's possible to select a data mock individually without selecting a testset.

> If a data mock is selected/unselected after enabling a testset, this test will be unselected automatically.

<a name='test'/>

## Test

### Adding a new testset

1. Go to `Settings` screen
1. Tap on `Open Data Folder`
1. Open the `test` folder
1. Create new testset JSON file (ex. /test/test01.json) following convention below
1. Go to `Test` screen
1. Tap on `Options > refresh screen` or restart mockingbird
1. Done!

> If it's the first time, tap on `IMPORT` button at `Test` screen, add new testset and tap `REFRESH`.

#### Testset JSON Convention:

```json
{
    "title": "testset name",
    "description": "a description for this testset",
    "tests": [
        "data01",
        "data02"
    ]
}
```
> 'data01' is the name of JSON data file with mock information (you don't need to add .json extension).


### Selecting a testset

[[images/test_select.png]]

1. Go to `Test` screen
1. Tap on any testset available to enable it
1. Done!

<a name='data'/>

## Data

### Adding a new data mock

1. Go to `Settings` screen
1. Tap on `Open Data Folder`
1. Open the `data` folder
1. Create new data JSON file (ex. /data/data01.json) following convention below
1. Go to `Data` screen
1. Tap on `Options > refresh screen` or restart mockingbird
1. Done!

> If it's the first time, tap on `IMPORT` button at `Data` screen, add new testset and tap `REFRESH`.

#### Data JSON Convention:

```json
{
    "title": "data mock title",
    "group": "a group name",
    "description": "a description for this data mock",
    "type": "GET",
    "code": 200,
    "url": "/api/v1/record",
    "payload": "{json}"
}
```
> The 'type' and 'url' are used for pattern matching, and 'code' and 'payload' are returned to the device.

> The 'payload' should be a stringified JSON.

### Selecting a data mock

[[images/data_select.png]]

1. Go to `Data` screen
1. Tap on any data available to enable it
1. Done!

### Changing data on the fly

While using mockingbird you can change data content on the fly, without need to open json, edit file and refresh screen, so you can play with data faster. 

[[images/data_edit.png]]

To change data on the fly you just need to:
1. Select the specific data mock
1. Change whatever you need on the editor
1. Done!

> You don't need to save or refresh anything using the real-time data editor.