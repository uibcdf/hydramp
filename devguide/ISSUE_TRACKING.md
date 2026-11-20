# HydrAMP issue tracking

Use the [private Forgejo tracker](https://git.uibcdf.org/MolI/hydramp/issues)
for internal work. Keep links to their original projects for historical
references and use GitHub for public reports.

## Migration checkpoint

The authenticated GitHub capture of the UIBCDF fork on 2026-11-20 returned
zero issues, pull requests and comments. The Forgejo issue and pull-request
lists were also empty. Future migrations can compare newly visible records
with this capture. [GitHub fork](https://github.com/uibcdf/hydramp)

The Git import preserved `master` at
`6590d2f4c2963f25d30669052a4c4a857e0e7279`. The tracked DVC references for
data, models, results and wheels are present in Git. Their payloads depend
on separate DVC storage and were outside the verified Git transfer.

Cite new internal issues as `MolI/hydramp#number` or with the complete
Forgejo URL. Reports specific to the upstream project belong in its
tracker. [Upstream repository](https://github.com/szczurek-lab/hydramp)
