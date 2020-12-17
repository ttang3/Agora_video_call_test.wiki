# How to: create your own Agora Video and Desktop Sharing App on Windows 10
Have you ever considered creating a real-time communications application similar to Zoom?

There’s usually a steep learning curve in implementing real-time video communication, which can discourage many developers. Thankfully, the [Agora.io SDK](https://docs.agora.io/en/Agora%20Platform/downloads) is a great and easy solution for this!

In this guide, we’ll walk through all the steps you need to build a social media application on Windows that supports video and Desktop Sharing communication from scratch.

## Prerequisites
1. A basic understanding of Windows C/C++ and UI programming.
2. Agora.io Developer Account.
3. Microsoft VIsual studio 2019 on Windows 10 and 2 Windows 10 laptops with Camera.

Note: While no Windows Win32  and Windows UI programming knowledge is needed to follow along, certain basic concepts won’t be explained along the way.

You can find [My Demo App](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/agora_video_call_test.exe) as a reference for this article. Also, you can find [Agora Video SDK API](https://docs.agora.io/en/Video/API%20Reference/cpp/index.html) documents here.

## Overview
1. [Set Up New Project](#SetUpNewProject)
2. Download Agora Video Windows SDK
3. Implement Video Call Functionality
4. Implement Video Device Check Functionality
5. Implement Desktop Sharing Functionality

## Set Up New Project <a name="SetUpNewProject"></a>
To start, let’s open Visual Studio 2019 and create a new blank project.

1. Open Visual Studio 2019. 
2. use MFC wizard to create a new MFC UI project.
3. Following instructions, click finish.
Assuming your project is created under C:/Agora_video_call_test/video_call

## Download Agora Video Windows SDK
   1. Download Agora Video Windows SDK from https://download.agora.io/sdk/release/Agora_Native_SDK_for_Windows_v3_2_0_FULL.zip
   unzip the SDK onto C:/Agora_video_call_test/video_call/sdk/libs, create the directory if it doesn't exist.
   2. Integrate the SDK, go to the project properties setting, change "Additional include dirtectories" and "Additional Library Dirtecories" as shown below.
![Change include file directory](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/include_dir.png)

And ![Change library directory](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/lib_dir.png)

## Implement Video Call Functionality

