# History, regression guards and audit leads

Sources: 31 GitHub commit messages at the inspected baseline; current changelog and source; maintainer's historical design/testing conversation. The private conversation is not part of this shared skill. Historical assertions must be checked against current code.

## Established regression guards
| Historical failure | Preserve / verify |
| --- | --- |
| Editing IP/hostname ignored or falsely rejected | Clone, exclude current object, apply accepted result |
| Multi-host lines lost aliases; IPv6 dropped | Parse every hostname; support both families |
| Commented IP-only lines crashed; absent comment crashed lookup | Ignore non-mappings, safe optional comments |
| Duplicate entries could not be edited independently | Reference identity in GUI, not hostname-only row selection |
| Failed save disabled Save; failed load could erase file | Dirty state only cleared on commit; editing blocked after load failure |
| Quadratic save | Single bulk validation and serialization, sibling temp replacement |
| Recursive GetType / stale sort comparer | Nonrecursive comparer selection per current modifier |
| Turkish culture search | OrdinalIgnoreCase and CultureScope regression |
| Tab-only matching and comment injection | Whitespace parsing, reject line breaks/control chars |
| Mixed EOL on newly created HOSTS | Environment.NewLine in generated header and lines |
| Default Notepad launch failed | Preserve FileOpen shell execution and quoting (e381420) |
| Leaked native icon handles | Clone icon and destroy original handle |
| Unreadable dark ComboBox with black rectangle | Custom paint only in dark DropDownList, native light |
| Constructor virtual call before palette initialization | Guard in OnDropDownStyleChanged |
| Dark title bar not applied in Load | OnHandleCreated and live refresh |
| Confusing captions and fixed old theme label | Active theme text, clear English labels, version in title |

Commit b7409db added v1.2 tests/theme/parser/save fixes. b3d4871 removed System.Resources.Extensions (previously added in 3b0043a); e72ce5a adjusted resource configuration; inspect final configuration rather than historical commands. e381420 updated FileOpen to explicit UseShellExecute. Installer update 4594967 leaves current version 1.2. Conversation's 308/310 Mono cases and 288/289 earlier are not current Windows results.

## Open audit leads (static observations, not permission to fix outside scope)
- **Data integrity:** GetMappings drops non-mapping lines and WriteMappings regenerates DefaultHeader. Ordinary comments/malformed lines and layout may disappear on GUI save. Design a lossless document model only if authorized; test semantic and byte-level preservation separately.
- **Data integrity:** Main has no visible conflict check against external file changes since load; File.Replace can replace another editor's changes. Validate snapshot identity and conflict handling, including permissions and rollback, before claiming safe concurrent writes.
- **Data integrity:** HostsEncoding defaults to ANSI and ReadAllText/ReadAllLines may detect BOM; later writes use configured encoding rather than detected original. Test non-ASCII data and fallback behavior; no silent substitution. File.Replace has no backup argument in current GUI; README's backup language is not evidence that a persistent backup exists.
- **Error handling:** File.Delete in SaveHostsFile Finally can throw; cleanup failure may mask primary error. Direct library write/delete methods do not share GUI atomic guarantees.
- **API consistency:** Add rejects same hostname across both families while GUI allows one of each; MappingInfo overloads Disable/Remove target entire hostname. Decide desired backward-compatible API behavior before changing. Verify disable/enable conflict rules and mixed active/disabled duplicates.
- **Validation:** IPv4 leading-zero strings pass the decimal octet shape check but IPAddress.TryParse may use different numeric semantics; verify Windows behavior. MappingSearch empty text bypasses invalid condition checks. Do not silently rewrite validators in an unrelated task.
- **Security:** permissive hostname token grammar and GetNavigationUrl's scheme passthrough are not sufficient to validate external launch targets; future browser navigation must restrict valid schemes and never execute arbitrary custom protocols. Test with inert strings and no process launch.
- **Responsiveness:** synchronous whole-file read/write and ListView rebuilding on each search can be costly for large blocklists. Profile first; keep full data and filters consistent, do not trade safety for speed.
- **UI:** ThemeManager event lifetime and queued BeginInvoke during disposal/handle recreation need targeted Windows tests. Do not claim Mono color discrepancies establish Windows defects. Verify selection restoration after rescan, where new MappingInfo instances replace old references.
