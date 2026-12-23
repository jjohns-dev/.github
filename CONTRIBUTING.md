# Contributing

- Small fixes, such as a typo or a documentation tweak, can go straight to a pull request.
- For anything larger, open an issue first and agree the approach there.
- Keep each pull request to a single function or a single concern.

## Making a change

1. Fork the repository, or clone it if you have write access.
2. Create a branch from `main`.
3. Make the change, with tests and help for anything new.
4. Run the repository's checks.
5. Open a pull request.

For the PowerShell module repositories, the checks are:

```powershell
./Build/build.ps1 -ResolveDependency -TaskList Test
./Build/build.ps1 -ResolveDependency -TaskList Analyze
```

Use [approved verbs](https://learn.microsoft.com/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands) for function names, and include comment-based help.

## Merging

Commits on `main` must be signed, and pull requests are squash merged.
