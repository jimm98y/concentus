# Jimm98y.Concentus

A pure C# implementation of the [Opus](https://opus-codec.org/) audio codec: the Opus encoder and decoder, the multistream codecs, the repacketizer and a port of the libspeexdsp resampler. It does not read or write `.ogg`/`.opus` files and does not handle RTP.

This package is a fork of [Concentus](https://www.nuget.org/packages/Concentus) 2.2.2 by Logan Stromberg, tuned for servers that encode and decode many streams at once. Its output is byte for byte the same as Concentus 2.2.2.

## How it differs from Concentus 2.2.2

- **No allocations per frame.** Encoding, decoding (including packet loss concealment and FEC) and resampling allocate nothing once a codec has been created, so the garbage collector has nothing to do in the audio path.
- **SIMD on .NET 7 and later.** The CELT encoder's hot loops, the FFT, the pitch analysis and the resampler use `Vector128`, which maps to NEON on ARM64 and SSE on x64. Each lane does exactly what the scalar code does, which is why the output does not change.
- **Shared resampler tables.** Resamplers with the same quality, ratio and filter length share one read-only sinc table instead of building one each.
- **No zeroing of scratch buffers** that libopus leaves uninitialized and that are always written before they are read.
- **Targets:** .NET 11, .NET 10, .NET 8, .NET Standard 2.0 and .NET Framework 4.5.2. The .NET builds have no package dependencies.

## Replacing Concentus

The assembly inside is `Concentus.dll`, with the same namespaces, public API and signing key as the original, and a higher assembly version (2.2.3.0). Existing code needs no changes: replace the `Concentus` package reference with this one.

If another package you use depends on the original `Concentus`, add this package to your project as well. The build then keeps only this `Concentus.dll`, because its assembly version is higher, and that library uses it too. On .NET Framework, SDK-style projects add the needed binding redirect automatically.

This works only while this package's assembly version is higher than the original's. A newer release of the original Concentus would take its place again.

## Usage

```csharp
using Concentus;
using Concentus.Enums;

// 20 ms of 48 kHz stereo: 960 samples per channel, interleaved
const int FrameSize = 960;
short[] pcm = new short[FrameSize * 2];
byte[] packet = new byte[1275];
short[] decoded = new short[FrameSize * 2];

IOpusEncoder encoder = OpusCodecFactory.CreateEncoder(48000, 2, OpusApplication.OPUS_APPLICATION_AUDIO);
encoder.Bitrate = 64000;
int packetLength = encoder.Encode(pcm, FrameSize, packet, packet.Length);

IOpusDecoder decoder = OpusCodecFactory.CreateDecoder(48000, 2);
int samplesPerChannel = decoder.Decode(packet.AsSpan(0, packetLength), decoded, FrameSize);
```

Resampling 44.1 kHz stereo to 48 kHz:

```csharp
IResampler resampler = ResamplerFactory.CreateResampler(2, 44100, 48000, 5);

short[] input = new short[441 * 2];   // 10 ms of 44.1 kHz, interleaved
short[] output = new short[480 * 2];  // 10 ms of 48 kHz
int inLength = 441, outLength = 480;  // samples per channel; on return, how many were used and written
resampler.ProcessInterleaved(input, ref inLength, output, ref outLength);
```

### Native libopus

`OpusCodecFactory` uses a native libopus instead of this C# code when it finds one, for example from the [Concentus.Native](https://www.nuget.org/packages/Concentus.Native) package. To always use the C# implementation:

```csharp
OpusCodecFactory.AttemptToUseNativeLibrary = false;
```

## License

The same BSD-style license as Opus and Concentus; see the LICENSE file in the package. Source: https://github.com/jimm98y/concentus
