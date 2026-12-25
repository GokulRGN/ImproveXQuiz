# ImproveX Quiz

Question packs for the ImproveX app.

- `manifest.json`: the list of packs every user's app reads.
- `manifest-test.json`: the same list, read only by the tester's phone, for checking a new set first.
- `packs/`: one JSON file per question set (set2.json, set3.json ...).
- `converter.html`: turns the Excel question sheet into a pack file.

Set 1 (the first 2000 questions) is built into the app, so `packs` starts empty.
