# Field notes

Things that went wrong in real engagements with read-only PowerShell assessment
tooling, and what each one teaches. Every entry is a way for a tool to report
something false while looking like it worked. None of it is specific to any
client.

The common thread: **a check that could not run must say so.** "Not read" and
"nothing found" are different results. A report that mixes them up says a
machine is safe because nobody looked.

## Reading results

**An empty search is not "not affected."** An empty vulnerability search for a
CVE means "not affected" in only one of five situations. The others: the asset
has no agent, the agent is not checking in, the check for that CVE does not
exist yet, or the search scope left the asset out. Before you call an empty
result clean, check agent coverage, agent freshness, check availability and
scope.

**Coverage comes before findings.** "We assessed 200 servers and found three
problems" is dangerous when 150 were never reached. Lead with targeted, reached
and not reached.

**A failed lookup is not a negative answer.** A DNS timeout says nothing about
the name. Only an authoritative "name does not exist" means a stale record.
Reading a slow VPN as a list of stale computer objects is an easy mistake.

**Composite permission flags need an equality test.** `GenericAll` is several
bits. `$rights -band GenericAll` is true for plain read access, so every read
permission comes out as full control. Use `($rights -band $flag) -eq $flag`.

**Self-updating agents leave a stale version number in Add/Remove Programs.**
Read the version from the newest component folder or the binary, then fall
back to the uninstall entry.

## Event logs and sign-in data

**`Get-WinEvent -MaxEvents` truncates silently.** On a busy domain controller,
one noisy service account can fill the cap in hours. The result then covers a
day, not the window you asked for. Report the time range actually returned,
not the one requested.

**Entra ID keeps sign-in logs for 30 days on most licenses.** A long read that
starts near the 30-day edge fails partway with `410 Gone` once the oldest pages
expire. Read one day at a time, oldest first, start a little inside the edge,
and save each finished day. A missed month cannot be reconstructed later.

## Running long jobs

**Console QuickEdit pauses scripts.** In a classic console window, one click
selects text and stops output, and the script with it, until a key is pressed.
An overnight run can sit at one line for days and look exactly like a slow
server. Fieldkit turns QuickEdit off for its own session.

**Put the slow tool last.** If one tool takes all night, flag it and run it
after the quick ones, so the quick results are not hostage to it.

## Signing in to Microsoft cloud tools

**Admin consent needs the tick box.** A Global Administrator has to run the
first sign-in and tick *Consent on behalf of your organization*. Assigning the
app under *Users and groups* is not consent. Consent without the tick covers
only the account that clicked. Until then, sign-in sits at "request pending".

**Consent for one set of scopes does not cover another.** Intune read scopes
(`DeviceManagement*.Read.All`) need their own approval. A tool that signs in
fine and then fails every check is usually missing a scope. Compare the scopes
granted with the scopes requested, and name the gap.

**Windows Terminal hides the sign-in window.** On Windows 11 the default
terminal can put the Microsoft account broker (WAM) sign-in box behind itself,
where it cannot be brought forward, and the sign-in waits forever. Detect
`$env:WT_SESSION` and use device-code sign-in, or reopen in `conhost.exe`.
Conditional Access may block device code, so offer both.

**A failed sign-in can look like a timeout.** "The task was canceled" is also
how a cancelled token request surfaces. A retry loop that treats it as
transient reopens the sign-in prompt again and again. Stop on authentication
errors; retry only on 429, 5xx and genuine timeouts.

**Module version pins collide.** An assessment module that pins an older
Microsoft Graph version can sit beside a newer Graph that other tools need.
Import the in-range version explicitly with `-RequiredVersion` before calling
it. Do not run a "reset dependencies" command that uninstalls the newer one.

## PowerShell traps

- **`if ($collection)` is false for an empty collection.** Test with
  `$null -ne $x`.
- **`return , $list` inside a helper whose callers wrap it in `@()`** produces
  a one-item list holding the whole array. Every count becomes 1. Test helpers
  with zero, one and two items under 5.1.
- **`$PSScriptRoot` is empty inside `param()` defaults** under
  `powershell.exe -File`. Resolve paths after the `param()` block.
- **`powershell.exe -File x.ps1 -Name A,B` does not split on commas.** Split
  the string yourself.
- **In a `-replace` replacement string, `$_` means the whole input.** Use
  `String.Replace()` for literal text.
- **`Read-Host -AsSecureString` reads the console, not piped input**, so
  scripted tests of that prompt go out of step.
- **`New-CimSessionOption -Protocol Dcom` cannot take `-PacketPrivacy` in
  5.1** (it is a separate parameter set). Use `-Impersonation Impersonate
  -PacketIntegrity -PacketPrivacy`.
- **Localized output.** Group names, `auditpol` text and many error messages
  are translated. Look up groups by well-known SID, read audit policy by
  subcategory GUID, and use error codes rather than messages.

## Installers and updates

**Never delete before the replacement has landed.** An update that removes the
old files and then fails to copy leaves nothing. Check the new package is
complete, move the old version aside, copy, and put the old version back if the
copy fails.

**Test an upgrade from the version the client actually has**, not only from the
previous release. Clients skip versions, and a step that moves retired files
can strand a machine that never had the files it expects.

**Keep what the user added.** A tool dropped into `Tools\` by hand is not in the
package. Carry it over on update.
