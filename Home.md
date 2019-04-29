This is a repository for the test suite for _DirectX Tool Kit for DirectX 12_ on [GitHub](https://github.com/Microsoft/DirectXTK12).

# Setup

* `cd mypath`
* `git clone https://github.com/Microsoft/DirectXTK12.git`
* `cd DirectXTK12`
* `git clone https://github.com/walbourn/directxtk12test.git Tests`
* `git clone https://github.com/Microsoft/DirectXTK12.wiki.git wiki`

# Coverage

The BasicAudio and SimpleMath tests are in the [DirectX Tool Kit for DirectX 11 Test Suite](https://github.com/walbourn/directxtktest).

## DirectXTK_Tests_Desktop_2015_Win10, DirectXTK_Tests_Desktop_2017_Win10, DirectXTK_Tests_Desktop_2019_Win10

This test covers the DirectX 12 graphics components for Windows desktop (aka Windows classic) on Windows 10 along with input and audio.

## DirectXTK_Tests_Windows10

This covers the DirectX 12 graphics components for Universal Windows Platform (UWP) apps along with input and audio.

> When run on UWP on Xbox One, you must have Game Mode enabled for DirectX 12 to work correctly (otherwise on a development machine it will fall back to WARP12, and on a retail machine it will fail to run at all). It's recommended you set the option _Treat UWP apps as games by default_ in the [Device Portal](https://docs.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-xbox) for your development & testing Xbox One consoles. See [this blog post](https://blogs.msdn.microsoft.com/chuckw/2017/12/15/directx-and-uwp-on-xbox-one/) for more information.

## Xbox One
This repo does contains the Xbox One XDK test artifacts, but building them requires access to the [Xbox One XDK](https://developer.xboxlive.com/). See the [wiki](https://github.com/Microsoft/DirectXTK12/wiki/DirectXTK#xbox-one-xdk) for details on building the required shaders.

They are built using individual ``x_XboxOneXDK_2015.sln`` / ``x_XboxOneXDK_2017.sln`` files. Note also that the 2015 and 2017 versions use the same intermediate file folders so you should only build one set or the other.

# Command line options

The PC versions of the test suite support the following command-line switches:

* ``-forcewarp`` Forces the use of the WARP12 software device. Normally this only gets used as a fallback if no hardware is found.

> Note that WARP12 is only available on Developer Systems with the Windows 10 _Graphics Tools_ optional feature enabled. It's not supported for retail systems.

* ``-minpower`` When run on Windows 10 April 2018 Update (Version 1803) and built using VS 2017 (15.7 update) with the Windows 10 SDK (17134), the test suite will prefer the use of ``DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE`` devices by default. If this switch is provided, then it will prefer the use of ``DXGI_GPU_PREFERENCE_MINIMUM_POWER`` instead. This primarily impacts hybrid graphics systems to force selection between AMD/NVIDIA discrete vs. Intel integrated devices.

* ``-adapter:n`` Forces the use of a particular adapter at index ``n`` (0-based). If the adapter index is invalid, you'll end up with WARP12 if it's available.