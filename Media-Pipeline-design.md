'''
// libobs/obs-output.h
// the capturer will push video frame through this function.
// the name of the function is not defined here, only the signature
// Most importantly, you already have the video Frame at disposal.
struct obs_output_info {
  // ...
  void (*raw_video)(void *data, struct video_data *frame);
  void (*raw_audio)(void *data, struct audio_data *frames);
};

// plugin/obs-outputs.c
extern struct obs_output_info XXXX_output_info;
bool obs_module_load(void)
{
  obs_register_output(&XXXX_output_info);
  return true;
}

// XXXX-stream.cpp
// this is where you get to define the name of each of the function
// basically this is a function map for the given output.
extern "C" {
  struct obs_output_info XXXX_output_info = {
    "XXXX_output", //id
    OBS_OUTPUT_AV |  OBS_OUTPUT_SERVICE | OBS_OUTPUT_MULTI_TRACK, //flags
    XXXX_stream_getname, //get_name
    XXXX_stream_create, //create
    XXXX_stream_destroy, //destroy
    XXXX_stream_start, //start
    XXXX_stream_stop, //stop
    XXXX_receive_video, //raw_video
    XXXX_receive_audio, //raw_audio
    // ...
  };
}

// XXXX-stream.cpp
// here is the implementation of the frame handler.
// since this is generic for all ons-output, we push it to the parent class
// WebRTCStream::onVideoFrame
extern "C" void XXXX_receive_video(void *data, struct video_data *frame)
{
  //Get stream
  WebRTCStream* stream = (WebRTCStream*)data;
  //Process audio
  stream->onVideoFrame(frame);
}

// WebRTCStream.cpp
// we pass the frame to our "fake" video capturer to insert it in the webrtc pipeline
void WebRTCStream::onVideoFrame(video_data *frame)
{   
    //Calculate size
    videoCaptureCapability.width = obs_output_get_width(output);
    videoCaptureCapability.height = obs_output_get_height(output);
    videoCaptureCapability.videoType = webrtc::VideoType::kNV12;    
    //Calc size
    uint32_t size = videoCaptureCapability.width*videoCaptureCapability.height * 3 / 2;
    //Pass it
    videoCapture->IncomingFrame(frame->data[0], size, videoCaptureCapability);
}

// WebRTCStream.cpp
// At construction time, we had already wired up the videoCapture object with the rest of the webrtc pipeline:
// capturer => source => track => stream => peer connection
WebRTCStream::WebRTCStream( ...)
{
  //Create peer connection
  pc = factory->CreatePeerConnection(config, &constraints, NULL, NULL, this);
  //Create the media stream
  rtc::scoped_refptr<webrtc::MediaStreamInterface> stream = factory->CreateLocalMediaStream("obs");
  //Create capturer
  VideoCapturer* videoCapturer = new VideoCapturer(this);
  videoCapturer->Init(videoCapture);
  //Create video source
  rtc::scoped_refptr<webrtc::VideoTrackSourceInterface> videoSource = factory->CreateVideoSource(videoCapturer, NULL);
  //Add video
  video_track = factory->CreateVideoTrack("video", videoSource);
  //Add stream to track
  stream->AddTrack(video_track);
}

// the rest is done pretty automatically by the webrtc stack. Example:
// modules/video_capture/video_capture_impl.h
// Implement VideoCaptureExternal
// |capture_time| must be specified in NTP time format in milliseconds.
int32_t IncomingFrame(uint8_t* videoFrame,
                      size_t videoFrameLength,
                      const VideoCaptureCapability& frameInfo,
                      int64_t captureTime = 0) override;
'''