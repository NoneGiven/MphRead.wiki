MPH uses pre-rendered movie files in a format called VX, which was developed by ActImagine (now Nintendo European Research & Development or NERD), while FH uses an earlier version of the format called FV. VX files are used by other Nintendo DS games, but FV is exclusive to First Hunt.

The movie files are decoded in real time. A separate file is used for the top screen and (optionally) bottom screen, and in cases where both screens are used, stereo audio is implemented by using the top screen's audio for the left channel and bottom screen's for the right channel. VX video is encoded as a variant of H.64, while both VX and FV use encoded 16-bit PCM for audio. More specific information on the codecs may be added to this page in the future.

## VX

### Header

- Size: 0x30 (48)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | char[] | Magic | `VXDS`
0x04 | 4 | uint | FrameCount | Number of video frames.
0x08 | 4 | uint | FrameWidth | Width of a video frame in pixels. Always a multiple of 16. Always 256 in MPH.
0x0C | 4 | uint | FrameHeight | Height of a video frame in pixels. Always a multiple of 16. Always 192 in MPH.
0x10 | 4 | fx | FrameRate | Video frame rate in unsigned, fixed-point format with 16 bits for integral digits and 16 bits for fractional digits. Always 983040 (15.0 fps) in MPH.
0x14 | 4 | uint | Quantizer | Video quantizer value between 12 and 161.
0x18 | 4 | uint | SampleRate | Audio sample rate is Hz. Always 22050 (22.05 KHz) in MPH.
0x1C | 4 | uint | StreamCount | Audio stream count. Always 1 in MPH.
0x20 | 4 | uint | MaxDataSize | Maximum size in bytes of the video and audio data of any one frame. Always an even number.
0x24 | 4 | uint | ExtradataOffset | Offset in the file to the audio extradata.
0x28 | 4 | uint | SeekTableOffset | Offset in the file to the seek table entries.
0x2C | 4 | uint | SeekTableCount | Number of seek table entries. Always 1 in MPH.

### Audio Extradata

- Size: 0xC34 (3124)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 3072 | short[] | LpcCodebooks | A 3D array of size 3 x 64 x 8 = 1536 containing LPC codebook values.
0xC00 | 16 | short[] | ScaleModifiers | An array of size 8 containing scale modifier values.
0xC10 | 32 | int[] | LpcBase | An array of size 8 containing LPC base values.
0xC30 | 4 | int | ScaleInitial | The initial scale value.

### Seek Table Entry

- Size: 8

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x0 | 4 | int | FrameIndex | The 0-based index of the frame this seek table entry points to.
0x4 | 4 | int | FrameOffset | Offset in the file to the start of that frame's data (points to the frame's data size value).

In MPH, seeking is not used, and the lone seek table entry always has a frame index of 0 and offset of 48 (the first frame after the header).

### Frame Data

- Size: 4 + variable

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x0 | 4 | ushort | DataSize | The size in bytes of the remaining frame data, inclusive of the following two bytes for the audio frame count.
0x2 | 4 | ushort | AudioFrameCount | Number of audio frames that are part of this video frame. Always 11 or 12 in MPH.
0x4 |  |  | Video Data | Bit stream
<span></span> |  |  | Audio Data | Bit stream

The first frame's data begins immediately after the 48-byte file header. The video data is padded to 16-bit alignment before the audio data begins. Because there is no specified size for the video data, the only way to locate the audio data is to parse the video data.

Each audio frame decodes to 128 16-bit PCM samples. The number of audio frames per video frame depends on the video frame rate and audio sample rate.

More details about the codecs may be added to this section in the future.