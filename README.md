# About

[![build](https://github.com/rgl/windows-powershell-command-line-arguments/actions/workflows/build.yml/badge.svg)](https://github.com/rgl/windows-powershell-command-line-arguments/actions/workflows/build.yml)

A Windows PowerShell module to convert a windows command line to and from an array of arguments.

## Usage

```powershell
Import-Module .\WindowsCommandLine
ConvertTo-WindowsCommandLine @(
    "PowerShell.exe",
    "-File", ".\Tests\dump.ps1",
    "-message", "test",
    "-commandLine", (
        ConvertTo-WindowsCommandLine `
            "cmd.exe",
            "/C",
            "echo Hello, World!"
    ))

$ca = ConvertTo-WindowsCommandLineCommandAndArguments @("PowerShell.exe", "-Command", "`$args | Convert-ToJson", "arg1", "arg 2")
$st = New-ScheduledTask `
    -Action (
        New-ScheduledTaskAction `
            -Execute $ca.Command `
            -Argument $ca.Arguments
    )
[xml]$stx = $st | Export-ScheduledTask
$stx.Task.Actions.Exec.Command
$stx.Task.Actions.Exec.Arguments
$st | Register-ScheduledTask `
    -TaskName Test `
    -Force


Start-Process 
Invoke-WindowsCommandLine -Arguments @("PowerShell.exe", "-Command", "`$args | Convert-ToJson", "arg1", "arg 2")
```

## Tests

Manually execute the tests:

```powershell
Install-Module -Name Pester -Scope CurrentUser -RequiredVersion 5.7.1
Import-Module Pester -Version 5.7.1
Invoke-Pester -Output Detailed
```
