# AgoraLab SDK Analysis

## Platform 
  * Android(Java Interface)
  * iOS(ObjC Interface)
  * Windows(C++ Interface)
  * Mac(Objc Interface)
  * Web Plugin/Non-Plugin(JS Interface)

## APIs
  createAgoraRtcEngine    //Create RTC Engine
  IRtcEngine::initialize  //Initialize RTC Engine,  parameters are event handler and appId
  IRTCEngine::setChannleProfile //Set Channel profile,   the parameter can be COMMUNICATION,  BROADCASTING or GAME
  IRTCEngine::joinChannel  //Join conference,  create a conference if it is not existed. 
  IRTCEngine::enableAudio  // default on
  IRTCEngine::disableAudio 
  IRTCEngine::enableVideo  // default off
  IRTCEngine::disableVideo 
  IRTCEngine::setVideoProfile // set video max resolution, frame rate, bitrate. 
  IRTCEngine::setLocalVideo // set window handle, render mode for local video
  IRTCEngine::setRemoteVideo // set window handle, render mode for remote video specified by the UID
  IRTCEngine::startProview  // start video 
  IRTCEngine::stopPreview   // stop video
    
  

  
  