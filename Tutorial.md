## Tutorial

1. <a href="#overview">Overview</a>
1. <a href="#requirements">Requirements</a>
1. <a href="#steps">Steps</a>

<a name='overview'/>

## Overview

In this tutorial, you'll be able to capture a real data transaction from an iOS application, and modify the content returned from the server.

To focus on mockingbird operations, we're going to use an already made sample app created by 'Corey Davis' on `raywenderlich.com`. The app's purpose is downloading some 'Star Wars' data from `https://swapi.dev`.

<a name='requirements'/>

## Requirements

1. [Download the sample app from raywenderlich](https://www.raywenderlich.com/6587213-alamofire-5-tutorial-for-ios-getting-started)
1. [Download a mockingbird data sample](https://github.com/Farfetch/mockingbird/wiki/files/mockingbird_startrek.zip)
1. [Make sure to have the target (real device or simulator) configured](https://github.com/Farfetch/mockingbird/wiki/Configuring-Device)
1. [Follow the steps to install testset and data mocks](https://github.com/Farfetch/mockingbird/wiki/Test-&-Data)

<a name='steps'/>

## Steps

1. Open the sample app on Xcode and run to see if it's running. You should see:

> [[images/tutorial_01.png]]

2. Select the first cell to see some details. You should see:

> [[images/tutorial_02.png]]

3. Start the 'server' and 'proxy' on mockingbird and see if data is already being captured. You should see:

> [[images/tutorial_03.png]]

4. To change data using the testset's sample, go to `Test` screen and select 'Star Trek'. On the device, kill the app and re-open, to make sure data will be downloaded again. Now you should see mocked data: 

> [[images/tutorial_04.png]]

5. Select the first cell again to see the mocked details. You should see: 

> [[images/tutorial_05.png]]

> Notice that everytime a data mock is accessed, will increase a counter so you have sure everything is working. Also you will see the mock being used on capture timeline with green color.

> [[images/tutorial_06.png]]

> [[images/tutorial_07.png]]
