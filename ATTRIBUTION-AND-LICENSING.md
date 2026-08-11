# Attribution & licensing policy

Binding for every repository in the Truekit organisation.

## 1. We do not vendor other people's code

A kit contains **our work only**. Third-party components are referenced in
`manifest/upstream.yml` with a pinned commit and fetched at install time.

Because we distribute only what we wrote, an upstream licence never propagates
to our repository or constrains our users. This holds for any upstream,
including GPL and AGPL.

## 2. When code may be included

Only when the upstream licence is **permissive**: MIT, BSD, ISC, Apache-2.0.
Required: keep the licence text and copyright notice; for Apache-2.0 also keep
`NOTICE` and state that the file was modified.

**Never included:** projects with no licence file (default is all rights
reserved), CC-BY-NC, and GPL/AGPL. Those are referenced, never copied.

## 3. Attribution

Every repository ships `ATTRIBUTION.md`: source, URL, commit, licence, what was
taken, what was changed. A missing file is a blocking error.

## 4. How we write about projects

We report what we checked and the limits of that check. A negative conclusion is
phrased as "did not fit this job, because …" — never as a judgement of the
authors.

## 5. Our licence

Code we write is MIT unless a repository states otherwise.
