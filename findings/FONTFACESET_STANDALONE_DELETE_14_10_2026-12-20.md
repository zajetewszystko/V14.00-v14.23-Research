# PS5 14.10 — standalone FontFaceSet.delete() semantics

**Date:** 2026-12-20  
**Target:** PS5 Guide WebKit; user agent reports PlayStation 5/14.10, WebKit 605.1.15 / Version 17.0  
**Probe:** fontfaceset-standalone-delete-semantics-v1  
**Evidence grade:** [M] for the submitted device result; one run

## Result

A JavaScript-created FontFace was added to document.fonts, loaded, deleted, re-added as the same object, then deleted again.

| Step | Result |
|---|---|
| Construct | status = unloaded |
| Add | has(face) = true; status = unloaded |
| Load | resolved; status = loaded; has(face) = true |
| First delete | returned = true; has(face) = false; status = loaded |
| Re-add same object | has(face) = true; sameObject = true; status = loaded |
| Second delete | returned = true; has(face) = false; status = loaded |

The browser POST was received by the host server (PS5 peer 10.0.1.22; GET /document/pl/ps5/ returned 200; RESULT SAVED, 864 bytes). The raw JSON submitted by the page is retained below.

## Raw result

\`\`\`json
{"test":"fontfaceset-standalone-delete-semantics-v1","run":"FFSmxv2zgjc","ua":"Mozilla/5.0 (PlayStation; PlayStation 5/14.10) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.0 Safari/605.1.15","started":"2026-12-20T00:01:32.280Z","events":[{"event":"CONSTRUCTED","t":"2026-12-20T00:01:32.282Z","status":"unloaded","family":"Codex1410-FFSmxv2zgjc"},{"event":"ADDED","t":"2026-12-20T00:01:32.283Z","has":true,"status":"unloaded"},{"event":"LOAD_RESOLVED","t":"2026-12-20T00:01:32.284Z","status":"loaded","has":true},{"event":"DELETED","t":"2026-12-20T00:01:32.284Z","returned":true,"has":false,"status":"loaded"},{"event":"READDED","t":"2026-12-20T00:01:32.285Z","has":true,"sameObject":true,"status":"loaded"},{"event":"DELETED_AGAIN","t":"2026-12-20T00:01:32.286Z","returned":true,"has":false,"status":"loaded"}],"done":true,"ended":"2026-12-20T00:01:32.286Z"}
\`\`\`

## Interpretation

On this reported 14.10 build, delete() removes a loaded standalone JS-created FontFace from FontFaceSet and returns true; the same FontFace object can be re-added and deleted again. This is a bounded API-lifecycle observation and is consistent with the method's ordinary set semantics.

This differs from the earlier CSS-connected observation, where delete() returned false and the face remained in the set while its stylesheet rule remained present: [14.10 CSS-connected FontFaceSet.delete observation](../evidence/14.10-fontfaceset-delete-css-connected-2026-12-19.md). The two cases exercise different ownership contexts; the difference alone does not establish a defect.

## Limits

- One run on one console; firmware identity is the user-agent value, not independent hardware attestation.
- No garbage-collection or memory-safety claim was tested. No UAF, reclaim, arbitrary read/write, or escalation is demonstrated.
- The page timestamps and host log timestamps differ by about 2m18s after timezone normalization; treat their clocks as unsynchronized. Event order inside the submitted JSON is preserved.
- The successful local("Arial") load is part of this run's result; availability may vary on another build.

## Artifacts

- Probe source: [fontfaceset-standalone-delete-semantics.html](../probes/phase13_webkit/fontfaceset-standalone-delete-semantics.html)
- Host evidence from the session: GET 200 and POST saved, 864 bytes from 10.0.1.22.
