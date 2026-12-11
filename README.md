# Nimbus Weather Station - DITA project with submodules

Test project for the submodule support of Content Fusion. Root map: `user-guide.ditamap`.

| Path                    | Repository              | Used through                                    |
|-------------------------|-------------------------|-------------------------------------------------|
| `shared/`               | `cf-sub-shared-content` | keys (`shared-keys.ditamap`), conrefs, image    |
| `shared/glossary/`      | `cf-sub-glossary`       | nested submodule; glossary map, `<term keyref>` |
| `modules/api-reference/`| `cf-sub-api-reference`  | `mapref` and `xref` from the main topics        |

The submodule URLs are relative (`../cf-sub-*.git`), so the four repositories must live side by side
in the same group/organization of the Git host.

Clone with `git clone --recurse-submodules <url>`.
