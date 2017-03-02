# AgoraLab SDK Analysis

## Platform 
  * Android(Java Interface)
  * iOS(ObjC Interface)
  * Windows(C++ Interface)
  * Mac(Objc Interface)
  * Web Plugin/Non-Plugin(JS Interface)

## APIs
  **createAgoraRtcEngine**    *//Create RTC Engine*

  **IRtcEngine::initialize**  *//Initialize RTC Engine,  parameters are event handler and appId*

  **IRTCEngine::setChannleProfile** *//Set Channel profile,   the parameter can be COMMUNICATION,  BROADCASTING or GAME*

  **IRTCEngine::setClientRole**  *// ONLY for BROADCASTING mode,  specify the user is broadcaster or  audience*

  **IRTCEngine::joinChannel**  *//Join conference,  create a conference if it is not existed.*

  **IRTCEngine::leaveChannel** *//Leave conference*

  **IRTCEngine::enableAudio**  *// default on*

  **IRTCEngine::disableAudio**

  **IRTCEngine::enableVideo**  *// default off*

  **IRTCEngine::disableVideo**

  **IRTCEngine::setVideoProfile**  *// set video max resolution, frame rate, bitrate*

  **IRTCEngine::setLocalVideo** *// set window handle, render mode for local video*

  **IRTCEngine::setRemoteVideo** *// set window handle, render mode for remote video specified by the UID*

  **IRTCEngine::startPreview**  *// start video*

  **IRTCEngine::stopPreview**   *// stop video*

  **IRTCEngine::startScreenCapture** *// start screen share,  the parameter is the handle of window,  NULL means share the full screen.*

  **IRTCEngine::setScreenCaptureWindow** *// set shared window handle*

  **IRTCEngine::stopScreenCapture** *// stop screen share*

  **IRTCEngine::muteLocalAudioStream** 
  
  **IRTCEngine::muteRemoteAudiostream**

  **IRTCEngine::muteLocalVideostream**

  **IRTCEngine::muteRemoteVideoStream**

  **IRTCEngine::setEncryptionSecret**  //

  **IRCEngine::setEncryptionMode**  *//  set encrption mode, default is AES-128-XTS*

  **IRTCEngine::createDataStream**  *//  for data share*

  **IRTCEngine::sendStreamMessage** *// send data to the attendees in the channel*

  **IRTCEngine::startRecordService**

  **IRTCEngine::stopRecordService**


##Reference
https://docs.agora.io/cn/
  
  