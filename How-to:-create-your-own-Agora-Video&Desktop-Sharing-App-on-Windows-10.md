
Have you ever considered creating a real-time communications application similar to Zoom?

There’s usually a steep learning curve in implementing real-time video communication, which can discourage many developers. Thankfully, the [Agora.io SDK](https://docs.agora.io/en/Agora%20Platform/downloads) is a great and easy solution for this!

In this guide, we’ll walk through all the steps you need to build a zoom like application on Windows 10 that supports video and Desktop Sharing communication from scratch.

## Prerequisites
1. A basic understanding of Windows C/C++ and UI programming.
2. Agora.io Developer Account.
3. Microsoft VIsual studio 2019 on Windows 10 and 2 Windows 10 laptops with Camera.

Note: While no Windows Win32  and Windows UI programming knowledge is needed to follow along, certain basic concepts won’t be explained along the way.

You can find [My Demo App](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/agora_video_call_test.exe) as a reference for this article. Also, you can find [Agora Video SDK API](https://docs.agora.io/en/Video/API%20Reference/cpp/index.html) documents here.

## Overview
1. [Set Up New Project](#SetUpNewProject)
2. [Download Agora Video Windows SDK](#download)
3. [Implement Video&Desktop Sharing Call Functionality](#implement)
4. [Build and Test](#build)

## Set Up New Project <a name="SetUpNewProject"></a>
To start, let’s open Visual Studio 2019 and create a new blank project.

1. Open Visual Studio 2019. 
2. use MFC wizard to create a new MFC UI project.
3. Following instructions, click finish.
Assuming your project is created under C:/Agora_video_call_test/video_call

## Download Agora Video Windows SDK  <a name="download"></a>
   1. Download Agora Video Windows SDK from https://download.agora.io/sdk/release/Agora_Native_SDK_for_Windows_v3_2_0_FULL.zip
   unzip the SDK onto C:/Agora_video_call_test/video_call/sdk/libs, create the directory if it doesn't exist.
   2. Integrate the SDK, go to the project properties setting, change "Additional include dirtectories" and "Additional Library Dirtecories" as shown below.
![Change include file directory](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/include_dir.png)

And ![Change library directory](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/lib_dir.png)

## Implement Video&Desktop Sharing Call Functionality <a name="implement"></a>
### Draw UI 

![UI](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/ui.png)
    
Following features are supported:
1. Input Channel name, start/Join a video call.
2. Start/Stop a Video device test (toggle button)
3. Mute/Unmute local Audio (toggle button)
4. Enable/disable local video (toggle button)
5. Start/Stop Desktop Sharing (toggle button)
6. Leave the video call
7. Search and Ping are for custom REST API call for test purpose, to be explained later.

### Handling in OnInitDialog()
1. [Initialize Agora Rtc Engine](#rtc)
2. [Implement RtcEngineEventHandler](#event)
3. [Setup local video Canvas](#local)

#### Initialize Agora Rtc Engine<a name="rtc"></a>
```
m_lpAgoraEngine = (IRtcEngine *)createAgoraRtcEngine(); 

RtcEngineContext ctx; 

ctx.eventHandler = &m_EngineEventHandler; 

ctx.appId = lpAppId; 

m_lpAgoraEngine->initialize(ctx);
```

lpAppId is Agora App ID, can read it from ini file, or set in the project resource file.
What is m_EngineEventHandler? That is event handler to handle events emitted by RTC Engine. 

#### Implement RtcEngineEventHandler<a name="event"></a>
```
	virtual void onJoinChannelSuccess(const char* channel, uid_t uid, int elapsed);
	virtual void onRejoinChannelSuccess(const char* channel, uid_t uid, int elapsed);
	virtual void onWarning(int warn, const char* msg);
	virtual void onError(int err, const char* msg);
	
	virtual void onLeaveChannel(const RtcStats& stat);
	
	virtual void onMediaEngineEvent(int evt);
	
	virtual void onFirstLocalVideoFrame(int width, int height, int elapsed);
	virtual void onFirstRemoteVideoDecoded(uid_t uid, int width, int height, int elapsed);
	virtual void onFirstRemoteVideoFrame(uid_t uid, int width, int height, int elapsed);
	virtual void onUserJoined(uid_t uid, int elapsed);
	
void CAgoraRtcEngineEventHandler::onFirstRemoteVideoDecoded(uid_t uid, int width, int height, int elapsed)
{
	if (m_hMainWnd == NULL)
		return;

	LPAGE_FIRST_REMOTE_VIDEO_DECODED lpData = new AGE_FIRST_REMOTE_VIDEO_DECODED;

	lpData->uid = uid;
	lpData->width = width;
	lpData->height = height;
	lpData->elapsed = elapsed;

        // Send message to dialog window
	::PostMessage(m_hMainWnd, WM_MSGID(EID_FIRST_REMOTE_VIDEO_DECODED), (WPARAM)lpData, 0);
}

LRESULT CAgoraVideoCallTestDlg::OnFirstRemoteVideoDecoded(WPARAM wParam, LPARAM lParam)
{
	LPAGE_FIRST_REMOTE_VIDEO_DECODED lpData = (LPAGE_FIRST_REMOTE_VIDEO_DECODED)wParam;

	VideoCanvas vc;

	vc.renderMode = RENDER_MODE_FIT;
	vc.uid = lpData->uid;
	vc.view = m_wndRemote.GetSafeHwnd();
        
        // After receiving message sent from the event handler, call RTC engine to set up wnd to show remote Video.
	m_lpAgoraRtcEngine->GetEngine()->setupRemoteVideo(vc);

	delete lpData;

	return 0;
}

```

#### Setup local video Canvas<a name="local"></a>

```

VideoCanvas vc;

vc.uid = 0;
vc.view = m_wndLocal.GetSafeHwnd();
vc.renderMode = RENDER_MODE_FIT;

m_lpAgoraRtcEngine->GetEngine()->setupLocalVideo(vc);
```
### Implement button event handler OnBnClicked...()

#### Join channel
```
if (m_useMediaToken != FALSE)
{
	m_lpAgoraRtcEngine->JoinChannel(m_strChannelName, 0, m_MEDIA_TOKEN);
}
else {
	m_lpAgoraRtcEngine->JoinChannel(m_strChannelName, 0, _T(""));
}
```
#### Mute/Unmute local audio
```
m_lpAgoraRtcEngine->MuteLocalAudio(TRUE)
// m_lpAgoraRtcEngine->MuteLocalAudio(FALSE)
```
#### Enable/Disable Local Video
```
m_lpAgoraRtcEngine->MuteLocalVideo(TRUE)
//m_lpAgoraRtcEngine->MuteLocalVideo(FALSE)
```
#### Leave channel
```
m_lpAgoraRtcEngine->LeaveChannel();
```

### Implement Video Device Check Functionality
```
m_VideoDeviceTestMgr = new AVideoDeviceManager(m_lpAgoraRtcEngine->GetEngine());
ret = m_VideoDeviceTestMgr->get()->startDeviceTest(m_wndLocal.GetSafeHwnd());
//m_VideoDeviceTestMgr->get()->stopDeviceTest();
```
### Implement Desktop Sharing Functionality
```
HWND hWnd;
hWnd = ::GetDesktopWindow();

ScreenCaptureParameters capParam;
agora::rtc::Rectangle rcCapWnd = { 0, 0, 0, 0};

ret = m_lpAgoraRtcEngine->GetEngine()->startScreenCaptureByWindowId(hWnd, rcCapWnd, capParam);
```
or 
```
ret = m_lpAgoraRtcEngine->GetEngine()->stopScreenCapture();
```
### Calling Custom REST APIs

#### Build your own Agora test REST Service
[How to build](https://github.com/ttang3/Agora_video_call_test/blob/main/agora_rest_test/README.md)

#### Calling Custom REST APIS.
Assuming the custom REST service is running on Windows 10 locally, then base URI is https://localhost:8889, which is set in ini file.
The two test REST Endpoints are:
```
https://localhost:8889/
https://localhost:8889/test/v1/ping
```
```
BOOL CAgoraRESTCall::AgoraRESTPing()
{
	string result = sendRequest(_base_uri + "/test/v1/ping");
	LPCSTR tmp = result.c_str();
	MessageBoxA(NULL, tmp, "ping_result", MB_OK);
        // Or parse the Json response here.
	return true;
}
```
## Build and Test  <a name="build"></a>
1. Click build in VS 2019
2. in X64 or x86 folder, click to run the EXE.

![EXE running](https://github.com/ttang3/Agora_video_call_test/blob/main/video_call/exe.png)

copy video_call/x64/(debug/release)/agora_video_call_test.exe, agora_rtc_sdk.dll and init.ini to another Windows 10 machine, run agora_video_call_test.exe on the Windows 10 laptop, input the same "ChannelName", click "join". Both sides should see each other, click the rest buttons.

Please refer to  [readme](https://github.com/ttang3/Agora_video_call_test/blob/main/README.md)

## All done! 

Should you have questions/concerns, please refer to [Agora Community](https://github.com/AgoraIO-Community)