# TODO

## Remove the old Foursquare API keys from git history
The keys have expired, so this is cleanup and not urgent. The current files are clean.

| Commit | Date | What it did |
|---|---|---|
| `8723a37` | 2020-12-04 | Added `CLIENT_ID` and `CLIENT_SECRET` (exploring venues) |
| `ebacad7` | 2020-12-22 | Added them again (Step 2 of PART 2) |
| `b468841` | 2021-05-27 | Added `CLIENT_ID` in a saved error output |
| `ba54fe0` | 2023-02-09 | Removed them from the files |

Commits between the first and last of these also contain the keys in their file snapshots.

- [ ] Merge or close open branches, and make a backup clone
- [ ] Rewrite the history. `git filter-repo --replace-text` replaces the values in every commit at once, which is safer here than an interactive rebase over notebook JSON
- [ ] Check that no commit contains the keys
- [ ] Force-push all branches, then re-clone any other copies. Every commit hash from `8723a37` onwards changes, including those in this table
- [ ] GitHub can keep serving old commits by hash. Ask GitHub Support to purge them if that matters

Do not write the key values in this file or in a committed script.

## Fix the Foursquare key check
Both notebooks print "Keys Import : Nailed It!" if any one of the four settings is present, because the condition uses `or`.

- [ ] Change `or` to `and` in `project/popularVenues_Toronto.ipynb`
- [ ] Change `or` to `and` in `project/marketHotspots_Helsinki.ipynb`
- [ ] Keep the saved outputs unchanged
