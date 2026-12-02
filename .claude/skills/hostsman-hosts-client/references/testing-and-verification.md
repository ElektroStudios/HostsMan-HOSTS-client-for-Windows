# Testing and verification

## Existing infrastructure
- `Source/HostsMan.Tests/HostsMan.Tests.vbproj`: SDK-style net48, MSTest 4.5.2, Microsoft.NET.Test.Sdk 18.11.0. Keep MSTest, do not convert to xUnit. `Tools/`: HostsLineFormatTests, HostsToolsTests, MappingValidatorTests, MappingSearchTests, ComparerTests, ListViewColumnSorterTests, WindowStickerTests. `UserInterface/`: FormsTests, ThemeManagerTests, ThemePaletteTests, ThemedControlsTests. `TestHelpers/`: TempHostsFile, CultureScope, ColorContrast. 209 TestMethod annotations in the inspected source; DataRow expands cases, so this is not a runtime test count.
- Use TempHostsFile.CreateHostsTools() and unique directory per test, UTF-8 without BOM, explicit fixture contents, exact byte assertions for integrity tests. Assert no access to production paths, restore all settings and shared theme/culture state in Finally/cleanup. Do not call Main.Shown or show a real Main form with default HostsObj in tests: it may create/read the real system file; inject isolated dependencies first. Do not invoke actual editor/browser/Explorer, clipboard, DNS or system changes in CI.
- Test real parser and writer behavior including multi-alias, IPv6, disabled entries, duplicate identity, malformed comments, culture Turkish, no comment, empty/invalid input, read/write failures and file integrity. For prospective fixes test failed saves and original bytes, external edits, conflicts, search projection and close outcomes. Use independent expected values, not the same parser to validate itself exclusively.
- Existing GUI classes use TestClass. For new UI/native tests require an appropriate STA context (STATestClass/STATestMethod or bounded STA helper supported by installed MSTest); don't assume existing tests are STA. Ensure UI objects disposed, global ThemeManager restored and no persisted My.Settings. Avoid parallel tests sharing state; use DoNotParallelize as needed. Check rendered behavior on Windows, not just assigned color values. Test high DPI and handle lifecycle manually where automation isn't reliable.
- Historical runs: first iteration reported 288/289 on Mono; second 308/310, with differences in default TextBox/ComboBox colors. These are historical claims, not verification of current code. Do not skip/relax Windows assertions because of Mono. Separate compatibility-probe results from native net48.

## Windows verification (PowerShell 5.1+ from repository root)
Inspect the real projects and tools before running; skip restore/build/test if requested static-only. Use an isolated checkout where necessary. Visual Studio MSBuild with net48 targeting pack is preferred. No live system HOSTS tests. The example uses explicit restore + build and VSTest TRX; verify SDK/runner compatibility before use. If tooling differs, use an equivalent supported command and record it.

```powershell
$solution = 'Source\HostsMan.sln'
$testProject = 'Source\HostsMan.Tests\HostsMan.Tests.vbproj'
$msbuild = Get-Command MSBuild.exe -ErrorAction SilentlyContinue
if (-not $msbuild) {
    $vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio\Installer\vswhere.exe'
    if (-not (Test-Path -LiteralPath $vswhere)) { throw 'MSBuild / vswhere not found.' }
    $msbuild = & $vswhere -latest -products '*' -requires Microsoft.Component.MSBuild -find 'MSBuild\**\Bin\MSBuild.exe' | Select-Object -First 1
    if ($LASTEXITCODE -ne 0 -or -not $msbuild) { throw 'MSBuild not found.' }
} else { $msbuild = $msbuild.Source }
& $msbuild $solution /restore /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('HostsMan-TRX-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $testProject -c Release --no-build --no-restore --logger 'trx;LogFileName=HostsMan.trx' --results-directory $results
$testExit = $LASTEXITCODE
$trx = @(Get-ChildItem -LiteralPath $results -Filter '*.trx' -File -Recurse)
if ($trx.Count -ne 1) { throw "Expected one TRX, found $($trx.Count). Test exit code: $testExit" }
[xml]$xml = Get-Content -LiteralPath $trx[0].FullName -Raw
$c = $xml.SelectSingleNode("/*[local-name()='TestRun']/*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $c) { throw 'Missing TRX counters.' }
foreach ($field in @('total','executed','passed','failed','inconclusive','notExecuted')) {
    if (-not $c.HasAttribute($field)) { throw "Missing TRX field: $field" }
}
$total = [int]$c.GetAttribute('total')
$executed = [int]$c.GetAttribute('executed')
$passed = [int]$c.GetAttribute('passed')
$failed = [int]$c.GetAttribute('failed')
$inconclusive = [int]$c.GetAttribute('inconclusive')
$notExecuted = [int]$c.GetAttribute('notExecuted')
Write-Host "Tests: total=$total executed=$executed passed=$passed failed=$failed inconclusive=$inconclusive notExecuted=$notExecuted exit=$testExit"
if ($testExit -ne 0 -or $total -le 0 -or $executed -ne $total -or $passed -ne $total -or $failed -ne 0 -or $inconclusive -ne 0 -or $notExecuted -ne 0) { throw 'Verification incomplete or failed; inspect TRX.' }
```

- CI currently uses `nuget restore` then Windows MSBuild; AppVeyor tests solution Release --no-build. The example is not a requirement to install or change tools. Check exit status after every command, inspect build warnings, verify fresh artifacts before --no-build and report actual counts. Do not clear global NuGet caches by default or invent Sonar flags.
- Linux/Mono may support reference-assembly compilation or isolated logic probes, not faithful WinForms/DWM/net48 native execution. Use temporary copies only for build workarounds, document exact substitutions and never deliver them as project changes. Do not fabricate passing tests, use fake stubs as native evidence or install toolchains without permission. Report static checks, compilation, tests and manual Windows verification separately.

## Manual Windows matrix
- With isolated test HOSTS path only: load mixed IPv4/IPv6 + aliases + disabled entries; edit duplicates, filter all three fields, bulk enable/disable, save failure, close Yes/No/Cancel and reload. Verify no real system writes.
- Light/Dark startup and live switching, repeat dialogs, ComboBox dropdown and keyboard, ListView header/selection/gridlines, disabled colors, icons, scaling at 100/150/200%, window snapping, actual title bar on Windows 10/11. Do not label unrun scenarios as passed.
