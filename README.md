# tanduna-gauntlet-prod-check

A small public repository used to check the production [Tanduna](https://tanduna.com) Gauntlet end to end.

Test quests on Tanduna point at this repository. Their pull requests are checked by the `Tanduna Gauntlet` check:

- the quest link;
- the claim;
- the path fence;
- the size limit;
- this repository's own CI.

The CI fails on purpose when a change adds the marker `FAIL_CI`, so a red build can be produced on demand.

Nothing here is a product. Issues and pull requests are test fixtures.
