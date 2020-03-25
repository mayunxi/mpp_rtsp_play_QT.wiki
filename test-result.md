```
    MppFrameFormat fmt  = mpp_frame_get_fmt(frame);
    MppBuffer buff = mpp_frame_get_buffer(frame);
    size_t size = mpp_frame_get_buf_size(frame);
    RK_U32 h = mpp_frame_get_height(frame);
    RK_U32 w = mpp_frame_get_width(frame);
    uint8_t *base = (uint8_t *)mpp_buffer_get_ptr(buff);
    //printf("size:%d,base:%d\n",size,base);
    if (base != NULL)
    {
        int bufLen = (w*h*3)/2; // yuv420 = rgb / 2

        timeval start,end;
        cv::Mat yuvImg;
        yuvImg.create(h*3/2, w, CV_8UC1);  //
        yuvImg.data = base;
        cv::Mat rgbImg;

        gettimeofday(&start,NULL);
        cv::cvtColor(yuvImg, rgbImg, CV_YUV420sp2RGB);
        gettimeofday(&end,NULL);
        float use_time = 1000*(end.tv_sec - start.tv_sec) + (end.tv_usec - start.tv_usec)/1000;
        printf("cvtClolor use time:%f\n",use_time);
        if (rgbImg.empty())
        {
            printf("rgbImg empty\n");
        }
        static int frame_count = 0;
        frame_count++;
        std::string fileName="img/"+std::to_string(frame_count)+".jpg";
       // printf("save pic:%d\n",frame_count);
        //bool ret  = cv::imwrite(fileName,rgbImg);
        static timeval last,now;
        gettimeofday(&now,NULL);
        float t = 1000*(now.tv_sec - last.tv_sec) + (now.tv_usec - last.tv_usec)/1000;
        printf("save pic:%d,%f\n",frame_count,t);
        last = now;
}
```
```
usr:admin,passwd:stfz2430
OPTIONS requst:OPTIONS rtsp://192.168.1.189:554/h264/main/av_stream RTSP/1.0
CSeq: 1
User-Agent: Darkise rtsp player 1.0


OPTIONS response:RTSP/1.0 200 OK
CSeq: 1
Public: OPTIONS, DESCRIBE, PLAY, PAUSE, SETUP, TEARDOWN, SET_PARAMETER, GET_PARAMETER
Date:  Tue, Jan 27 1970 23:43:05 GMT


describe requst:DESCRIBE rtsp://192.168.1.189:554/h264/main/av_stream RTSP/1.0
CSeq: 2
User-Agent: Darkise rtsp player 1.0
Accept: application/sdp


describe response:RTSP/1.0 401 Unauthorized
CSeq: 2
WWW-Authenticate: Digest realm="IP Camera(C2358)", nonce="f18c419d838a4aba23b532771d81b997", stale="FALSE"
Date:  Tue, Jan 27 1970 23:43:05 GMT


describe requst:DESCRIBE rtsp://192.168.1.189:554/h264/main/av_stream RTSP/1.0
CSeq: 3
Authorization:Digest username="admin",realm="IP Camera(C2358)",nonce="f18c419d838a4aba23b532771d81b997",uri="rtsp://192.168.1.189:554/h264/main/av_stream",response="a14af2192b351f7bd641b5ec998ad4d0"
User-Agent: Darkise rtsp player 1.0
Accept:application/sdp


describe response:RTSP/1.0 200 OK
CSeq: 3
Content-Type: application/sdp
Content-Base: rtsp://192.168.1.189:554/h264/main/av_stream/
Content-Length: 742

v=0
o=- 2331785937926 2331785937926 IN IP4 192.168.1.189
s=Media Presentation
e=NONE
b=AS:5100
t=0 0
a=control:rtsp://192.168.1.189:554/h264/main/av_stream/
m=video 0 RTP/AVP 96
c=IN IP4 0.0.0.0
b=AS:5000
a=recvonly
a=x-dimensions:1920,1080
a=control:rtsp://192.168.1.189:554/h264/main/av_stream/trackID=1
a=rtpmap:96 H264/90000
a=fmtp:96 profile-level-id=420029; packetization-mode=1; sprop-parameter-sets=Z00AKp2oHgCJ+WbgICAoAAADAAgAAAMBlCA=,aO48gA==
m=audio 0 RTP/AVP 8
c=IN IP4 0.0.0.0
b=AS:50
a=recvonly
a=control:rtsp://192.168.1.189:554/h264/main/av_stream/trackID=2
a=rtpmap:8 PCMA/8000
a=Media_header:MEDIAINFO=494D4B48010200000400000111710110401F000000FA000000000000000000000000000000000000;
a=appversion:1.0

setup requset:SETUP rtsp://192.168.1.189:554/h264/main/av_stream/trackID=1 RTSP/1.0
CSeq: 4
User-Agent: Darkise rtsp player 1.0
Transport: RTP/AVP/TCP;unicast;interleaved=0-1


setup response:RTSP/1.0 200 OK
CSeq: 4
Session:       1351887985;timeout=60
Transport: RTP/AVP/TCP;unicast;interleaved=0-1;ssrc=339237e0;mode="play"
Date:  Tue, Jan 27 1970 23:43:05 GMT


mpi: mpp version: 2dc830f0 author: sliver.chen [vp8e]: add vpu1 and vpu2 vp8e supprt.
mpp_rt: NOT found ion allocator
mpp_rt: found drm allocator
cvtClolor use time:253.000000
save pic:1,263835216.000000
cvtClolor use time:237.000000
save pic:2,239.000000
cvtClolor use time:227.000000
save pic:3,259.000000
cvtClolor use time:229.000000
save pic:4,251.000000
cvtClolor use time:218.000000
save pic:5,239.000000
cvtClolor use time:221.000000
save pic:6,243.000000
cvtClolor use time:238.000000
save pic:7,259.000000
cvtClolor use time:221.000000
save pic:8,243.000000
cvtClolor use time:220.000000
save pic:9,241.000000
cvtClolor use time:219.000000
save pic:10,241.000000
cvtClolor use time:221.000000
save pic:11,242.000000
cvtClolor use time:222.000000
save pic:12,244.000000
cvtClolor use time:238.000000
save pic:13,263.000000
cvtClolor use time:238.000000
save pic:14,261.000000
cvtClolor use time:222.000000
save pic:15,243.000000
cvtClolor use time:220.000000
save pic:16,246.000000
cvtClolor use time:223.000000
save pic:17,246.000000
cvtClolor use time:224.000000
save pic:18,250.000000
cvtClolor use time:222.000000
save pic:19,246.000000
cvtClolor use time:222.000000
save pic:20,249.000000
cvtClolor use time:224.000000
save pic:21,250.000000
cvtClolor use time:221.000000
save pic:22,246.000000
cvtClolor use time:223.000000
save pic:23,247.000000
cvtClolor use time:221.000000
save pic:24,246.000000
cvtClolor use time:220.000000
save pic:25,246.000000
cvtClolor use time:234.000000
save pic:26,260.000000
cvtClolor use time:221.000000
save pic:27,248.000000
cvtClolor use time:220.000000
save pic:28,246.000000
cvtClolor use time:219.000000
save pic:29,245.000000
cvtClolor use time:218.000000
save pic:30,244.000000
cvtClolor use time:246.000000
save pic:31,272.000000
cvtClolor use time:242.000000
save pic:32,271.000000
cvtClolor use time:232.000000
save pic:33,261.000000
cvtClolor use time:219.000000
save pic:34,246.000000
cvtClolor use time:224.000000
save pic:35,252.000000
cvtClolor use time:221.000000
save pic:36,248.000000
cvtClolor use time:216.000000
save pic:37,241.000000
cvtClolor use time:265.000000
save pic:38,292.000000
cvtClolor use time:229.000000
save pic:39,257.000000
```