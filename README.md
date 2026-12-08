# sy-tools.github.io

The organization site of `sy-tools`, served at the root of
`https://sy-tools.github.io/`. The project sites
([sy-subtitles](https://sy-tools.github.io/sy-subtitles/),
[sy-help](https://sy-tools.github.io/sy-help/)) are published by their own
repositories and are not affected by what is here.

It exists for the files a crawler reads only at the root of an origin, which
a project site cannot publish, and for `index.html`: the bare address
forwards to the portal at `/sy-subtitles/`, keeping the query and the `#`
route. The portal itself stays under its path, from which it derives its
repository, sign-in callback and service-worker scope.
