# Drittanbieter / Third-party notices

SDS Doctor wird nach Vorgabe des Projektinhabers kostenlos als kompilierte Anwendung bereitgestellt; der Entwicklungsquellcode ist nicht öffentlich und wird nicht unter eine Open-Source-Lizenz gestellt. Diese Abnahmefassung erteilt keine zusätzlichen Rechte an Profildaten, Fremdbestandteilen oder privaten Testaufzeichnungen. Deren Weitergaberechte sind vor Veröffentlichung gesondert zu klären. Die Wiki enthält keine Herstellerdateien und keine internen Protokollanalysen.

The project owner intends to provide SDS Doctor free of charge as a compiled, closed-source application. Development source code is private and is not placed under an open-source licence. This acceptance build grants no additional rights to profile data, third-party material or private test recordings. Their redistribution rights must be settled separately before release. The wiki includes neither manufacturer files nor internal protocol analyses.

- .NET 10: Microsoft, MIT and third-party notices copied unchanged from the exact runtime NuGet packages into `licenses/NETCore-LICENSE.txt`, `licenses/NETCore-THIRD-PARTY-NOTICES.txt` and `licenses/WindowsDesktop-LICENSE.txt`.
- System.IO.Ports: Microsoft, MIT, https://github.com/dotnet/runtime/blob/main/LICENSE.TXT
- Microsoft.Web.WebView2 SDK and Runtime: Microsoft software licence terms, https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution and https://www.microsoft.com/legal/terms-of-use . Runtime redistribution is governed by Microsoft's included licence terms. Evergreen updates itself; the bundled portable Fixed Version requires future package maintenance.
- Inno Setup 6.7.4: Jordan Russell / Martijn Laan, https://jrsoftware.org/files/is/license.txt . Compiler is a build tool, not a component of the diagnostic runtime.
- FTDI: no driver package is included. Official VCP driver download and terms: https://ftdichip.com/drivers/vcp-drivers/ . Installation remains optional via the official manufacturer package/Windows Update. The SDS Doctor installer does not overwrite existing drivers.

Exact WebView2 SDK licence/notice texts and System.IO.Ports third-party notices are retained under `licenses/`. The Fixed WebView2 runtime retains its vendor files, included LICENSE files and `show_third_party_software_licenses.bat`. The SBOM also identifies the Inno Setup engine and Evergreen offline installer contained only in the Setup distribution.

Included synthetic recordings are explicitly labelled SIMULATION. Private original recordings and the Python reference exist only in the local development archive, not in the portable or setup packages or wiki.


## Ergänzungen 0.1.22 / additions

SQLite is accessed through the existing Windows System32 winsqlite3.dll; no separate SQLite binary or NuGet package is redistributed. Native PDF output uses the included WebView2 printing engine, with no additional PDF library. CH340/CH341 and FTDI drivers are not bundled or installed by SDS Doctor. Their vendor terms and specific device compatibility require separate review.

Both Setup and Portable now contain Fixed WebView2. Setup additionally contains the complete Microsoft Evergreen offline installer, never an online bootstrapper. Exact package hashes are pinned. The Fixed runtime retains all vendor licence files and app-local runtime dependencies. Static x64 PE import inspection did not establish a need for a separate system VC++ redistributable; clean-system runtime tests remain open.

Inno Setup 6.7.4 identifies its compiler as "Non-commercial use only". Confirm the project's actual use satisfies its licence before public distribution. No general rights clearance is inferred from free-of-charge application distribution. Profile/DTC data and image rights require owner confirmation before release; candidate Suzuki mappings are not manufacturer-approved facts.

Development-only PDF inspection used PyMuPDF 1.26.7 under its own terms. That QA tool is not included in SDS Doctor, its runtime, its reproducible build or its CI. Private development archives and owner logs are excluded from all public release assets.


## Public Beta installer extraction component

Inno Setup uses its unmodified, vendor-supplied `is7z.dll` 25.01 (Igor Pavlov, copyright 1999–2025) only to extract SDS Doctor's embedded ZIP payload. It is not loaded by the diagnostic application and does not process user-selected archives in Setup. SHA256: f97cda058bfe97a7e9ced5cde7018bbc26e35155c3c7405c6146808f8d06806d.

The exact upstream 25.01 licence notice and full LGPL 2.1 text are included in `licenses/7zip-25.01-License.txt` and `licenses/7zip-LGPL-2.1.txt`; the Inno Setup licence is included in `licenses/Inno-Setup-License.txt`. Component-specific BSD notices and the unRAR restriction are retained in the upstream notice. Source and licence: https://github.com/ip7z/7zip/tree/25.01 ; Inno's build/source distribution: https://github.com/jrsoftware/issrc/tree/is-6_7_4 . These links concern third-party components, not SDS Doctor application source. Final project-specific redistribution/licence compliance and vendor vulnerability review remain owner acceptance items; inclusion of notices is not a legal clearance opinion.

FTDI review: the official driver licence summary restricts use to genuine FTDI components (https://ftdichip.com/driver-licence-terms/); its D2XX page also describes redistribution subject to intact licence information (https://ftdichip.com/drivers/d2xx-drivers/). No particular offline VCP package, its complete applicable licence, signature and supported device identities have been accepted for this release. Therefore no FTDI driver is bundled or installed, and existing drivers are not replaced. This remains a concrete optional-component limitation, not an assertion that all FTDI redistribution is prohibited.


## Offline-PDF-Schriften / Offline PDF fonts

Die Offline-Handbücher enthalten eingebettete Teilmengen der Bitstream-Vera-Schriften. Der unveränderte vollständige Lizenztext liegt in licenses/Bitstream-Vera-License.txt. ReportLab und markdown-it-py dienen ausschließlich der optionalen Dokumenterzeugung und sind keine Laufzeitabhängigkeiten der Windows-Anwendung.

The offline manuals embed subsets of Bitstream Vera fonts. The unchanged complete licence is supplied in licenses/Bitstream-Vera-License.txt. ReportLab and markdown-it-py are optional documentation-generation tools, not runtime dependencies of the Windows application. Existing unresolved project/profile/trademark rights remain unresolved.
