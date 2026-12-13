# Coding and artifacts

Describe the change where someone will notice it. For software, name the entry point, the action, and the result that should survive a reload or a second request. For a report, spreadsheet, or slide, say which comparison the reader needs to make and which numbers or relationships they must be able to check.

Point to the project's conventions, components, schemas, and examples. Explain where compatibility depends on a file, library, or exact output. Leave incidental implementation choices open. Separate local work from any permission to commit, publish, deploy, or change shared data.

## A useful test of the brief

"Fix duplicate receipts" leaves open whether two legitimate purchases can each get a receipt. Ask for one receipt per purchase, including when a response is lost and the same request is retried. Check both cases through the real caller.

Choose proof suited to the artifact, such as a focused regression test, build, recalculation, rendered page, or live walkthrough. Compare the result with what was requested, preserving adjacent behavior. Name any check the environment prevented.
