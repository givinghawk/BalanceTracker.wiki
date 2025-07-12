#### Configuration
Create/edit `plugins/BalanceTracker/config.yml`:

```yaml
# How often to check player balances (in seconds)
balanceCheckInterval: 300

# MySQL database configuration
mysql:
  host: "localhost"
  port: 3306
  database: "minecraft"
  username: "user"
  password: "pass"
```

**Options Explained**:
| Setting | Default | Description |
|---------|---------|-------------|
| `balanceCheckInterval` | 300 | Interval in seconds between balance checks (5 min) |
| `mysql.host` | localhost | MySQL server IP/hostname |
| `mysql.port` | 3306 | MySQL server port |
| `mysql.database` | minecraft | Database name |
| `mysql.username` | user | Database username |
| `mysql.password` | pass | Database password |

> **Note**: First run will automatically create required database tables

---

#### Setup Instructions
1. **Install Dependencies**:
   - Install [Vault](https://www.spigotmc.org/resources/vault.34315/)
   - Install a Vault-compatible economy plugin (EssentialsX, CMI, etc.)
   - Set up MySQL/MariaDB database

2. **Install Plugin**:
   - Place `BalanceTracker.jar` in your `plugins/` folder
   - Start/Restart server

3. **Configure Database**:
   - Edit `plugins/BalanceTracker/config.yml`
   - Fill in your database credentials
   - Restart server

4. **Verify Installation**:
   - Check console for "Database connected successfully"
   - Test with `/balancehistory YourUsername`

5. **Automatic Setup**:
   - Plugin creates these tables automatically:
     - `player_balances` (balance history)
     - `last_balances` (current balances)

---

#### Command Reference
| Command | Permission | Description |
|---------|------------|-------------|
| `/balancehistory <player>` | `balancetracker.history` | View last 10 balance changes |
| **Examples**: |
| `/balancehistory Notch` | | Check Notch's balance history |
| `/balancehistory Alex` | | View Alex's last changes |

**Command Output Example**:
```markdown
Balance changes for Notch (last 5 changes):
- Tue Jan 04 12:30:45 EST 2025: $1,250,000.00
- Mon Jan 03 18:22:10 EST 2025: $1,249,500.00
- Sun Jan 02 09:15:33 EST 2025: $1,200,000.00
- Sat Jan 01 14:05:21 EST 2025: $1,150,000.00
- Fri Dec 31 2024 23:59:02 EST: $1,000,000.00
```

---

#### Troubleshooting
**Common Issues**:
| Problem | Solution |
|---------|----------|
| **"Vault economy not found!"** | 1. Install Vault<br>2. Install economy plugin<br>3. Check Vault hooks with `/vault-info` |
| **MySQL connection issues** | 1. Verify credentials<br>2. Check firewall rules<br>3. Test connection with MySQL client<br>4. Ensure database exists |
| **No balance changes recorded** | 1. Check `balanceCheckInterval`<br>2. Verify player has balance changes > $0.01<br>3. Confirm economy plugin compatibility |
| **"Player not found" error** | 1. Player must have joined server at least once<br>2. Use exact username (case-sensitive) |
| **Purge not working** | 1. Verify server timezone<br>2. Check database `timestamp` format<br>3. Confirm purge runs at 4 AM server time |

**Advanced Troubleshooting**:
1. **Enable Debug Mode**:
   - Add to `config.yml`:
     ```yaml
     debug: true
     ```
   - Check logs for detailed balance check info

2. **Manual Database Checks**:
   ```sql
   -- Verify tables exist
   SHOW TABLES LIKE 'player_balances';
   
   -- Check recent records
   SELECT * FROM player_balances ORDER BY timestamp DESC LIMIT 10;
   
   -- View last balances
   SELECT * FROM last_balances;
   ```

3. **Connection Pool Errors**:
   - Add to MySQL URL in config:
     ```yaml
     mysql:
       jdbcParams: "?autoReconnect=true&useSSL=false"
     ```

---

#### Maintenance Tips
1. **Database Optimization**:
   - Run weekly: `OPTIMIZE TABLE player_balances`
   - Create cron job for monthly purges:
     ```sql
     DELETE FROM player_balances WHERE timestamp < UNIX_TIMESTAMP(DATE_SUB(NOW(), INTERVAL 60 DAY)) * 1000;
     ```

2. **Backup Recommendations**:
   - Exclude `player_balances` from frequent backups (use incremental)
   - Backup `last_balances` daily

3. **Performance Tuning**:
   - For large player bases (>10k):
     ```yaml
     balanceCheckInterval: 1800  # Increase to 30 min
     ```
   - Add MySQL indexes:
     ```sql
     CREATE INDEX idx_uuid_time ON player_balances (player_uuid, timestamp);
     ```

> **Note**: Plugin automatically purges records older than 60 days daily at 4 AM server time