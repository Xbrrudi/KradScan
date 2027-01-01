# Drittanbieter / Third-party notices

SDS Doctor is a free-of-charge, closed-source diagnostic application by Xbrrudi, independent of Suzuki and Microsoft. Its separate application source is not licensed under an open-source licence. Third-party components retain their own licences. Mandatory legal rights and open-source rights, including LGPL modification/replacement and reverse-engineering rights for debugging those changes, remain unaffected.

SDS Doctor ist kostenlos und Closed Source. Die folgenden Bedingungen betreffen jeweils die bezeichneten Fremdkomponenten. Sie machen die separate Diagnoseanwendung nicht zu Open Source. Herstellerprogramme, Originalhandbücher und private Originalaufzeichnungen werden nicht mitgeliefert; Beispiele sind als SIMULATION gekennzeichnet.

## Microsoft .NET and System.IO.Ports

.NETCore/WindowsDesktop runtime 10.0.16 and System.IO.Ports 10.0.16 use MIT terms with applicable third-party notices. Exact pinned texts are copied from the restored packages into licenses/NETCore-LICENSE.txt, licenses/NETCore-THIRD-PARTY-NOTICES.txt, licenses/WindowsDesktop-LICENSE.txt and licenses/SystemIOPorts-THIRD-PARTY-NOTICES.txt. These notices do not require disclosure of separate SDS Doctor source.

## Microsoft WebView2

SDK 1.0.4443.33: its package licence has BSD-3-Clause-form conditions. The exact licence and notice are provided as licenses/WebView2-SDK-LICENSE.txt and licenses/WebView2-SDK-NOTICE.txt.

Fixed Runtime 159.0.4402.78 is bundled app-locally in Setup and Portable. Setup additionally embeds the unchanged Microsoft Evergreen offline installer (SHA256 3676000d661ef2532b384d985c4e508862f3f7c0426a9e7c66895c28d9f0c8ac). Its browser version is not inferred from that installer version or hash. Runtime and SDK licences are distinct.

The official English and German runtime agreements are included unchanged in licenses/WebView2-Fixed-EULA.html, licenses/WebView2-Evergreen-EULA.html, licenses/WebView2-Fixed-EULA-de.html and licenses/WebView2-Evergreen-EULA-de.html. Both applicable runtime texts are displayed with explicit component-term consent in Setup and on normal first launch. A changed consent version requires agreement again. The terms apply only to the respective Microsoft components and preserve their stated mandatory-law and open-source exceptions. All original runtime notices and the vendor's show_third_party_software_licenses.bat are retained.

Microsoft Defender SmartScreen disclosure: SDS Doctor includes SmartScreen through WebView2. SmartScreen collects and sends end-user information to Microsoft. See https://aka.ms/privacy and https://learn.microsoft.com/en-us/microsoft-edge/privacy-whitepaper#smartscreen . WebView2 may transmit additional information described in its licence/privacy terms. Evergreen updates itself; the Fixed Runtime is maintained through new application packages. No Microsoft endorsement or standalone redistribution of the Runtime is claimed.

Microsoft guidance: https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution
Official runtime terms as displayed on the download page: https://developer.microsoft.com/en-us/microsoft-edge/webview2/

## Inno Setup 6.7.4

Copyright Jordan Russell and Martijn Laan. The exact versioned licence permits use, alteration and redistribution including commercial use under its conditions. Existing copyright/website notices remain intact; no authorship of Inno Setup is claimed. The compiler banner is not treated as an additional commercial-use prohibition. Full licence: licenses/Inno-Setup-License.txt. Sources: https://github.com/jrsoftware/issrc/tree/is-6_7_4 . The vendor's purchase FAQ states that purchase is not strictly required: https://jrsoftware.org/inno-setup/purchase .

## is7z.dll 25.01, Inno-adapted 7-Zip (Setup extraction only)

Copyright 1999–2025 Igor Pavlov; Inno adaptations by the Inno Setup maintainers. The unchanged vendor DLL has SHA256 f97cda058bfe97a7e9ced5cde7018bbc26e35155c3c7405c6146808f8d06806d and is dynamically loaded by the Inno engine to extract the application's embedded ZIP payload. The separate diagnostic application does not link to it.

LGPL-2.1-or-later, component-specific BSD terms and the unRAR restriction apply. Full original notices: licenses/7zip-25.01-License.txt and licenses/7zip-LGPL-2.1.txt. Do not use the unRAR code to create a RAR-compatible compressor. Rebuilding/replacing this library and reverse engineering to debug its modifications are not prohibited by SDS Doctor's terms.

Complete corresponding Inno-adjusted source is supplied inside both distributions at licenses/is7z-inno-25.01-source.zip, with provenance and build instructions in licenses/is7z-SOURCE.md. This third-party archive contains no private SDS Doctor source. The relevant source is the Inno merge 889d8a21719ba7f375a967f168cb4e3fd45ffb78, including Format7zFInno and compile/build scripts; the unmerged upstream update 34253a5e alone is insufficient. No byte-for-byte reconstruction of the vendor-signed DLL is claimed.

Source: https://github.com/jrsoftware/is7z/tree/889d8a21719ba7f375a967f168cb4e3fd45ffb78
Original 7-Zip project: https://www.7-zip.org/

## SQLite, drivers, fonts and documentation tools

SQLite is accessed through Windows System32 winsqlite3.dll; no separate SQLite binary is redistributed. FTDI, CH340/CH341 and Veepeak/ELM327 drivers are not bundled or installed. Existing drivers are not overwritten. A future driver bundle needs review of that exact package; it is not part of this distribution.

PDF manuals embed Bitstream Vera subsets. The unchanged licence is supplied as licenses/Bitstream-Vera-License.txt and help/Bitstream-Vera-License.txt. ReportLab and markdown-it-py are optional private documentation-generation tools, not application runtime dependencies. Diagnostic PDFs use WebView2. Development-only QA tools are not bundled.

## Profiles, artwork and names

The 31 December 2026 data review considers publication of the identified old technical profile definitions and short factual DTC descriptions reasonable. It does not grant permission to redistribute Suzuki programs, manuals, logos or original private captures. P0135 has C44 as its candidate; the unsupported C45 candidate was removed. P0130 retains the model-dependent C44/C45 candidates. These are not new physical validations or manufacturer approvals.

The approved healer/V2 icon was generated in ChatGPT and supplied by the project owner. No Suzuki/Microsoft logo or manufacturer lettering is represented in the checked final motif. This is not a promise of exclusive copyright in generated output.

SDS Doctor is not an official Suzuki product. Suzuki, SDS, FTDI and other names are used with their respective third-party rights preserved. Exact-name screening at DPMA, EUIPO and WIPO found no SDS Doctor result on 31 December 2026; older SDS marks exist. No worldwide exclusive name right or absence of all similarity risk is asserted. Preserve the independent-project identification and do not add manufacturer logos or official-approval claims.
