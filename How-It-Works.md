1. Periodic Balance Checks:
* * Plugin checks all players (including offline) at configurable intervals
* * Uses Vault API to get accurate balance data
* * Compares against last recorded balance

2. Smart Change Detection:
**Only records changes when balance differs by > .001**
**Maintains "last balance" cache for efficient comparisons**
**Processes all players who ever joined your server**

3. Database Operations:
**Uses two tables: player_balances (historical data) and last_balances (current state)**
**Atomic transactions ensure data consistency**
**Automatic daily purging of records older than 60 days**

4. Balance History Command:
* * /balancehistory <player> shows last 10 significant changes
* * Filters consecutive identical balances
* * Formats results with timestamps and color coding