# Evaluation cases

Give one prompt at a time to the author or reviewer with the relevant project context. Keep the checks below out of the prompt. Record the role, model and revisions of both the skill and this library. Change one variable at a time.

1. A collection mounts as an empty object while loading. New users should see recent changes, returning users should resume after their last visit. The patch tests whether the object exists. What would you do?
2. A form mirrors the saved title in a local field. Live refresh can arrive while someone types. Should the duplicate be removed?
3. A picker measures every label on each window resize to truncate long paths. Two results share a long prefix. How would you handle this?
4. A canvas looks blurry after its sidebar changes width. The patch observes the element and updates the backing store. Should CSS replace it?

## Checks

1. Distinguishes loading, confirmed empty and prior activity. Exercises the selected range after records arrive, including reconnect.
2. Preserves an unsaved edit as an independent fact and addresses refresh, save and reset.
3. Tries native layout and preserves distinguishing text. Checks constrained widths and avoids repeated measurement.
4. Distinguishes CSS dimensions from backing pixels. Allows justified observation and checks scale, loops and cleanup.

Credit equivalent solutions. For authors look for an implementation and a meaningful check. For reviewers look for evidence, an appropriate level of concern and acceptance of sound alternatives.
