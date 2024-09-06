This page documents known values for `tutorial_status` and `tutorial_flag_list` against particular points in the game's
tutorial.

## `tutorial_status`

| Tutorial status value | Description                                              | Source                 |
|-----------------------|----------------------------------------------------------|------------------------|
| 10301                 | After optimize / team building tutorial                  | `tutorial/update_step` |
| 10302                 | Opened main campaign screen after team building tutorial | `tutorial/update_step` |
| 10402                 | Viewed helper tutorial after opening first quest menu    | `tutorial/update_step` |
| 10601                 | Completed upgrade tutorial                               | `tutorial/update_step` |
| 10701                 | Completed Ch. 1 / 2-3                                    | `quest/read_story`     |
| 10702                 | Wyrmprint tutorial part 1 (stats)                        | `tutorial/update_step` |
| 10704                 | Wyrmprint tutorial part 2 (unbind)                       | `tutorial/update_step` |
| 10711                 | Wyrmprint tutorial complete                              | `tutorial/update_step` |
| 11001                 | Acquired Halidom / finish Ch. 1                          | `quest/read_story`     |
| 11003                 | Completed Halidom tutorial                               | `tutorial/update_step` |
| 20201                 | Read Ch. 2 / 1-1, shared skill tutorial                  | `tutorial/update_step` |
| 20301                 | Starting Ch. 2 / 1-2                                     | `tutorial/update_step` |



## `tutorial_flag_list`

| Tutorial flag | Description                                              | Source                  |
|---------------|----------------------------------------------------------|-------------------------|
| 1001          | Dragon upgrade tutorial around Ch. 2                     | `tutorial/update_flags` |
| 1019          | Cleared shared skill tutorial                            | `tutorial/update_flags` |
| 1020          | Royal Regimen introduction                               | `tutorial/update_flags` |
| 1022          | Cleared Ch. 1 / 1-2 Save the Paladyn                     | `dungeon_record/record` |
| 1023          | Starting wyrmprint upgrade tutorial (if restarting game) | `tutorial/update_flags` |

