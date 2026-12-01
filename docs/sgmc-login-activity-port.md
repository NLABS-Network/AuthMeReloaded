# SGMC Login Activity Logging

This document records the custom login activity logic ported onto the modular AuthMeReloaded branch. It is intended as a restore guide if this code is ever lost during another upstream sync.

Original custom commits to reference:

- `76ef1b9a` - `SGMC authorization addons`
- `6b7cc1d1` - `fix: rework logging feature`

Do not include `872b9ed0` (`sync with main repo`) when restoring this feature.

## Purpose

On every successful AuthMe login, write one row into the SGMC/core `activities` table:

```sql
INSERT INTO `activities`(`type`, `user_id`, `ip`, `country`) VALUES (1,?,?,?)
```

Column meanings:

- `type`: always `1`, representing `LOGIN_GAME`
- `user_id`: the numeric id from the AuthMe MySQL account row
- `ip`: the player's latest login IP
- `country`: the GeoIP country code for that IP

The insert is best-effort. `logSession` returns `void`; SQL exceptions are logged internally and do not block the AuthMe login flow.

## Current Project Layout

The current branch is modular. The old paths from the first implementation moved from:

```text
src/main/java/...
```

to:

```text
authme-core/src/main/java/...
```

All custom logic currently lives in `authme-core`, plus this note in `docs`.

## Restore Checklist

### 1. Restore Extra PlayerAuth Fields

File:

```text
authme-core/src/main/java/fr/xephi/authme/data/auth/PlayerAuth.java
```

Add fields:

```java
private Long id;
private String lastLoginCountry;
```

Add methods:

```java
public Long getId() {
    return id;
}

public String getLastLoginCountry() {
    return lastLoginCountry;
}

public void setLastLoginCountry(String lastLoginCountry) {
    this.lastLoginCountry = lastLoginCountry;
}
```

Add both values to `toString()` so debug output includes:

```text
! ID : ...
! Country : ...
```

In `PlayerAuth.Builder`, add:

```java
private Long id;
private String lastLoginCountry;
```

In `build()`, assign:

```java
auth.id = id;
auth.lastLoginCountry = lastLoginCountry;
```

Add builder methods:

```java
public Builder id(Long id) {
    this.id = id;
    return this;
}

public Builder lastLoginCountry(String lastLoginCountry) {
    this.lastLoginCountry = lastLoginCountry;
    return this;
}
```

### 2. Restore DataSource Extension Point

File:

```text
authme-core/src/main/java/fr/xephi/authme/datasource/DataSource.java
```

Add:

```java
/**
 * Logs a successful player login session to an external/core activity store.
 *
 * @param auth the PlayerAuth object with the latest login metadata
 */
void logSession(PlayerAuth auth);
```

File:

```text
authme-core/src/main/java/fr/xephi/authme/datasource/AbstractSqlDataSource.java
```

Add a default no-op implementation:

```java
@Override
public void logSession(PlayerAuth auth) {
    // Optional extension point for deployments with an external activity table.
}
```

This keeps SQLite and PostgreSQL compatible unless they need SGMC logging later.

File:

```text
authme-core/src/main/java/fr/xephi/authme/datasource/CacheDataSource.java
```

Delegate to the wrapped datasource:

```java
@Override
public void logSession(PlayerAuth auth) {
    source.logSession(auth);
}
```

This is important when cached datasource mode is enabled.

### 3. Restore MySQL User Id Loading

File:

```text
authme-core/src/main/java/fr/xephi/authme/datasource/MySQL.java
```

In `buildAuthFromResultSet(ResultSet row)`, add the AuthMe row id to the builder:

```java
return PlayerAuth.builder()
    .id((long) row.getInt(col.ID))
    .name(row.getString(col.NAME))
    ...
    .build();
```

This is what allows `activities.user_id` to reference the core account id.

### 4. Restore MySQL Activity Insert

In the same `MySQL.java` file, add:

```java
/**
 * Logs the session info to the core database activity table.
 *
 * @param auth the user profile to log
 */
@Override
public void logSession(PlayerAuth auth) {
    String sql = "INSERT INTO `activities`(`type`, `user_id`, `ip`, `country`) VALUES (1,?,?,?)";
    try (Connection con = getConnection(); PreparedStatement pst = con.prepareStatement(sql)) {
        pst.setLong(1, auth.getId() != null ? auth.getId() : 0);
        pst.setString(2, auth.getLastIp());
        pst.setString(3, auth.getLastLoginCountry());
        pst.execute();
    } catch (SQLException ex) {
        logSqlException(ex);
    }
}
```

Required imports should already exist in `MySQL.java`:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;
```

## 5. Restore Login Flow Hook

File:

```text
authme-core/src/main/java/fr/xephi/authme/process/login/AsynchronousLogin.java
```

Add import:

```java
import fr.xephi.authme.service.GeoIpService;
```

Add injected field near the other services:

```java
@Inject
private GeoIpService geoIpService;
```

In `doPerformLogin(Player player, PlayerAuth auth, boolean proxyInitiated)`, after:

```java
auth.setLastIp(ip);
```

set the country:

```java
auth.setLastLoginCountry(geoIpService.getCountryCode(ip));
```

Then keep:

```java
dataSource.updateSession(auth);
```

After the login success message:

```java
service.send(player, MessageKey.LOGIN_SUCCESS);
```

add:

```java
dataSource.logSession(auth);
```

The intended order is:

1. Get player IP
2. Update `realName`
3. Update `lastLogin`
4. Update `lastIp`
5. Resolve and set `lastLoginCountry`
6. Persist AuthMe session with `updateSession`
7. Send login success message
8. Insert SGMC activity with `logSession`

## 6. Restore Unit Test Support

File:

```text
authme-core/src/test/java/fr/xephi/authme/process/login/AsynchronousLoginTest.java
```

Add import:

```java
import fr.xephi.authme.service.GeoIpService;
```

Add mock:

```java
@Mock
private GeoIpService geoIpService;
```

Add a focused test similar to:

```java
@Test
void shouldLogSuccessfulLoginSession() {
    String name = "oscar";
    String ip = "203.0.113.45";
    Player player = mockPlayer(name);
    TestHelper.mockIpAddressToPlayer(player, ip);
    PlayerAuth auth = PlayerAuth.builder().id(7L).name(name).build();
    given(player.isOnline()).willReturn(true);
    given(playerCache.isAuthenticated(name)).willReturn(false);
    given(dataSource.getAuth(name)).willReturn(auth);
    given(commonService.getProperty(DatabaseSettings.MYSQL_COL_GROUP)).willReturn("");
    given(commonService.getProperty(PluginSettings.USE_ASYNC_TASKS)).willReturn(false);
    given(commonService.getProperty(RestrictionSettings.DISPLAY_OTHER_ACCOUNTS)).willReturn(false);
    given(commonService.getProperty(EmailSettings.RECALL_PLAYERS)).willReturn(false);
    given(geoIpService.getCountryCode(ip)).willReturn("VN");
    given(dataSource.getAllAuthsByIp(ip)).willReturn(Collections.singletonList(name));
    doReturn(false).when(asynchronousLogin).hasReachedMaxLoggedInPlayersForIp(player, ip);

    asynchronousLogin.forceLogin(player);

    assertThat(auth.getLastLoginCountry(), equalTo("VN"));
    verify(dataSource).updateSession(auth);
    verify(dataSource).logSession(auth);
}
```

Also add:

```java
import java.util.Collections;
```

And include the settings import used by the test:

```java
import fr.xephi.authme.settings.properties.EmailSettings;
```

## Verification

Run these checks after restoring:

```bash
git diff --check
mvn -pl authme-core test
```

If Maven is unavailable, at minimum inspect:

```bash
rg -n "private Long id|getLastLoginCountry|lastLoginCountry" authme-core/src/main/java/fr/xephi/authme/data/auth/PlayerAuth.java
rg -n "void logSession|activities|getCountryCode|shouldLogSuccessfulLoginSession" authme-core/src/main/java authme-core/src/test/java
```

Expected important locations after restore:

- `PlayerAuth` has `id` and `lastLoginCountry`
- `DataSource` exposes `void logSession(PlayerAuth auth)`
- `AbstractSqlDataSource` has a no-op `logSession`
- `CacheDataSource` delegates `logSession`
- `MySQL` loads `.id((long) row.getInt(col.ID))`
- `MySQL.logSession` inserts into `activities`
- `AsynchronousLogin` injects `GeoIpService`
- `AsynchronousLogin` calls `auth.setLastLoginCountry(geoIpService.getCountryCode(ip))`
- `AsynchronousLogin` calls `dataSource.logSession(auth)`
- `AsynchronousLoginTest` verifies the successful login session logging path

## Operational Assumptions

- The SGMC/core `activities` table exists in the same MySQL database connection used by AuthMe.
- The `activities` table accepts `type`, `user_id`, `ip`, and `country`.
- GeoIP may return `"LOCALHOST"` or `"--"`; those values are still logged as-is.
- The feature is currently MySQL-specific. Other SQL datasources no-op through `AbstractSqlDataSource`.
