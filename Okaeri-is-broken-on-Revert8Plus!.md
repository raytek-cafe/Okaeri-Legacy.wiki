Revert8Plus has a Windhawk mod that breaks Firefox (& Forks).

The temp fix is to add okaeri.exe (Or any fork that is broken) to the Exclusion list of Windhawk.

- Open Regedit.
- Go to `HKEY_LOCAL_MACHINE\SOFTWARE\Windhawk\Engine\Settings` and add a string named `Exclude` with `okaeri.exe` or `okaeri.exe|marble.exe` to exclude okaeri or both okaeri and marble on Windhawk.
- Restart Windows.