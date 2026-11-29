# ShinkiEMU Leaf adapter

The adapter under `shinki/` builds the experimental native C++ engine from
[dorakyuraduang/whitealbum2-Android](https://github.com/dorakyuraduang/whitealbum2-Android)
at `e5b9dcd22123fdb51a5c3db24d76f81afbb3ce68`. It runs the existing VM and
SDL software renderer on a session worker, exposes a C ABI v3 frame lease, and
uses the engine's save and preference services rooted at the selected directory.
The optional entry scene and script archive are supplied by the host.
The Android shared library uses AAudio so it can be loaded without SDLActivity.

Two engine fixes accompany the adapter. The VX voice command now distinguishes
the chapter and line operands, and archive lookup accepts the case used by the
original files on a case-sensitive filesystem. The regression fixtures are
synthetic. The Vorbis decoder includes the standard string header for MSVC.
The game installation is provided by the player.

The ABI header is from Project-Shinkirou/ShinkiEMU at
`1114b4ccf772557637dc6545d153356b31c0f1c4`, with its MIT and Apache-2.0
licenses alongside the header. The engine's LICENSE, NOTICE.md and
THIRD_PARTY_NOTICES.md and the original dependency notices continue to apply.
The native engine has partial game coverage. The upstream AOT host is a
separate implementation.
