# Publishing a study as a GitHub Gist

Use this guide when the user asks for Gist delivery. Keep the finished local note so the reader can use it even if publication fails.

## Confirm the destination and audience

Check the active GitHub host, account, and Gist access with `gh auth status` or the authenticated integration. Honor the requested visibility. The default is a secret Gist, which anyone with the link can read. Tell the user which visibility you used. Remove credentials and keep material local when permission to disclose it is unclear.

## Upload and verify

Use the exact Markdown file, keeping its repository URL and revision intact. Add `--public` only for an explicitly public upload.

```bash
gh gist create /abs/path/project-study.md --desc "Codebase study of <project> at <short-sha>"
```

Save the returned URL. Check the metadata for visibility and compare the raw file byte for byte with the local note.

```bash
gh gist view <GIST_URL> --raw --filename project-study.md
```

If the upload times out, look for the result with `gh gist list --limit 5` and verify the candidate before attempting another upload. If the outcome is still uncertain, report that uncertainty. Update an existing Gist only when the user identifies it as the target. Preserve sibling files and existing visibility.
