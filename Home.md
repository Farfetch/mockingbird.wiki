
![](https://github.com/Farfetch/mockingbird/blob/master/docs/logo_medium.png)

1. <a href="#what">What is?</a>
1. <a href="#how">How it works?</a>

<a name="what" />

## What is?

Mockingbird was designed to simplify software testing, by easily mocking any system using HTTP/HTTPS, allowing a team to test and develop against a service that is not complete or is unstable or just to reproduce planned/edge cases.

<a name="how" />

## How it works?

The following diagram shows what happens when you make a request to a server using Mockingbird:

[[images/diagram.png]]

For each transaction received:

1. If a request pattern matches with a specific mock, the response will be changed and sent back to the device
1. If there is no match, the original response will be sent back to the device

For more details, please read sections:

1. [How to configure mockingbird](https://github.com/Farfetch/mockingbird/wiki/Configuration)
1. [How to configure your device](https://github.com/Farfetch/mockingbird/wiki/Configuring-Device)
1. [How to create Test and Data](https://github.com/Farfetch/mockingbird/wiki/Test-&-Data)
1. [How to save a Snapshot and Replay](https://github.com/Farfetch/mockingbird/wiki/Record-&-Replay)
1. [Step by Step tutorial](https://github.com/Farfetch/mockingbird/wiki/Tutorial)