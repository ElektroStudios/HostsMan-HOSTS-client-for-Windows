# Repository and engineering standards

## Inspected baseline
- Repository: https://github.com/ElektroStudios/HostsMan-HOSTS-client-for-Windows
- Baseline: master, `459496722a461599aa4a821f9fe1c55a4f7f96d5`, version 1.2.0.0. The attached source matched the remote blobs for eleven key files after CRLF-to-LF normalization. Treat these versions as a snapshot; re-read actual files before editing.
- `Source/HostsMan.sln`: classic `Source/HostsMan/HostsMan.vbproj` (WinExe, net48, AnyCPU, Prefer32Bit=False) and SDK-style `Source/HostsMan.Tests/HostsMan.Tests.vbproj` (net48, AnyCPU, Prefer32Bit=False, MSTest 4.5.2, Microsoft.NET.Test.Sdk 18.11.0). Tests reference the application through ProjectReference and InternalsVisibleTo("HostsMan.Tests").
- Application currently has no PackageReference or packages.config. `System.ValueTuple` is a framework reference, not a reason to add a NuGet package. `System.Resources.Extensions` was intentionally removed by b3d4871; application and Sonar build set `GenerateResourceUsePreserializedResources=false`. Do not resurrect old dependencies or override this to make an alternative build convenient.
- No requireAdministrator manifest in this baseline. Reading should work without requiring elevation; saving may fail with access denied. Do not introduce mandatory elevation, UAC bypass or ACL changes without a separate explicit request and risk analysis.

## Code map (relative to Source/HostsMan)
| Location | Responsibility |
| --- | --- |
| `Tools/HostsTools.vb` | File API, nested MappingInfo and ParsedLine, parse/format, add/remove/disable, whole-file writer |
| `Tools/MappingValidator.vb` | Strict IP, hostname and comment validation |
| `Tools/MappingSearch.vb` | Ordinal case-insensitive field filtering |
| `Tools/ListViewColumnSorter.vb` | Text/numeric/date comparison and sort modifiers |
| `Tools/CenteredMessageBox.vb`, `Tools/WindowSticker.vb` | Dialog centering and window snapping |
| `UserInterface/Main.vb` | In-memory mappings, edit commands, search, save and close |
| `UserInterface/MappingForm.vb`, `UserInterface/About.vb` | Validated editor and version display |
| `UserInterface/Controls/` | ThemedForm, ThemedListView, ThemedComboBox, ToggleSwitch |
| `UserInterface/Theming/`, `UserInterface/IconHelper.vb` | Palettes, theme manager, DWM/native APIs, strip renderer, icon ownership |
| `My Project/ApplicationEvents.vb`, `Settings.settings` | Restore AppTheme before form creation |

## Coding rules
- VB.NET .NET Framework 4.8 only. Use Option Strict On, Option Explicit On, Option Infer Off, explicit local and lambda parameter types, meaningful English identifiers, English messages and Microsoft-style XML documentation (including private members). Preserve existing regions and copyright notices. No decorative filler in XML docs.
- Use supported APIs only; no Span/Memory APIs or modern ThrowIf helpers unavailable on net48. Use explicit Argument* exceptions for invalid programmer input; parsing external text may deliberately return no mapping. Do not conflate these contracts.
- Prefer iterative traversal, explicit loops in hot paths and deterministic comparison. Preserve string comparison semantics; do not use culture-sensitive lowercasing for hostnames or search. Avoid recursive methods that traverse user-controlled data. Use ConfigureAwait(False) for context-independent async work; retain UI thread affinity for WinForms.
- Keep UTF-8 BOM and CRLF in existing VB source; preserve actual file encoding and EOL for other files. HOSTS data encoding is a separate concern.
- Maintain explicit Compile entries in the classic project and normal SDK globbing in tests. Preserve designer/resx/generated settings metadata; edit designer files only when required by the requested UI task. Do not copy entire older projects over user-modified files. Preserve the existing solution/project IDs, startup object, references and resource declarations.
- Preserve user changes and scope. No automatic pull/reset/clean, commits, dependency upgrades or broad modernization. When working on a supplied ZIP, use it as the source of truth even if GitHub differs.
