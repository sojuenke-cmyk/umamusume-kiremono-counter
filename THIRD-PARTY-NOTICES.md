# 同梱している第三者のソフトウェア

配布用の `UmaKiremonoCounter.exe` には .NET ランタイム（WPF を含む）を同梱しています。
同梱物には次のライセンスが適用されます（このアプリ自体の MIT ライセンスの対象外です）。

| 対象 | ライセンス | 文書 |
| --- | --- | --- |
| `coreclr.dll` など単一ファイルに含まれる .NET ランタイム、`Microsoft.DiaSymReader.Native.*.dll`、`PresentationNative_cor3.dll`、`vcruntime140_cor3.dll`、`wpfgfx_cor3.dll` | .NET Library License | `licenses/dotnet-library-license.txt` |
| `D3DCompiler_47_cor3.dll` | Windows SDK License | <https://learn.microsoft.com/legal/windows-sdk/license> |
| 上記以外の .NET ランタイム | MIT | `licenses/dotnet-runtime-LICENSE.txt` |
| 上記以外の WPF（Windows Desktop ランタイム） | MIT | `licenses/windowsdesktop-runtime-LICENSE.txt` |
| .NET が利用する第三者のソフトウェア | 各ライセンス | `licenses/dotnet-runtime-THIRD-PARTY-NOTICES.txt`、`licenses/dotnet-ThirdPartyNotices.txt` |

`licenses` フォルダは配布用の ZIP に入っています（ビルドに使った .NET から publish 時にコピーします）。
exe を使用・再配布するときは、これらの条件にも従ってください。

参考: [License information for .NET on Windows](https://github.com/dotnet/core/blob/main/license-information-windows.md)
