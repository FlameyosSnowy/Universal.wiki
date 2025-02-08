# Default ConnectionProvider
The default ConnectionProvider is a class that abstracts the usage of `DriverManager.getConnection(jdbcUrl)`

But we can take this a step further.

# Using a custom Connection Provider
Universal has a class called `HikariConnectionProvider`, and while Universal doesn't ship with HikariCP (it is just compiled for HikariConnectionProvider), you can use this class if you have implemented HikariCP in your build tool (Such as Gradle or Maven)

Here's how you can use it:
```java
MySQLRepositoryAdapter<User> adapter = MySQLRepositoryAdapter
        .builder(User.class)
        .withCredentials(MySQLCredentials.builder()
                .database("testdb")
                .host("localhost")
                .username("flameyosflow")
                .port(3306)
                .password("...")
                .build())
        .withConnectionProvider(HikariConnectionProvider::new) // Like this
        .build();

adapter.createRepository();
```

# Creating your custom ConnectionProvider
This is how you create a new ConnectionProvider: (This is how HikariConnectionProvider is made)

```java
public class HikariConnectionProvider implements ConnectionProvider<Connection> {
    private final HikariDataSource dataSource;

    // unused
    public HikariConnectionProvider(@NotNull MySQLCredentials credentials) {
        HikariConfig config = new HikariConfig();

        defaultConfig(credentials, config);

        this.dataSource = new HikariDataSource(config);
    }

    public HikariConnectionProvider(@NotNull MySQLCredentials credentials, @NotNull EnumSet<Optimizations> optimizations) {
        HikariConfig config = new HikariConfig();

        if (optimizations.contains(Optimizations.RECOMMENDED_SETTINGS)) {
            config.addDataSourceProperty("cachePrepStmts", "true");
            config.addDataSourceProperty("prepStmtCacheSize", "250");
            config.addDataSourceProperty("prepStmtCacheSqlLimit", "2048");
            config.addDataSourceProperty("useServerPrepStmts", "true");
            config.addDataSourceProperty("useLocalSessionState", "true");
            config.addDataSourceProperty("cacheResultSetMetadata", "true");
            config.addDataSourceProperty("rewriteBatchedStatements", "true");
            config.addDataSourceProperty("maintainTimeStats", "false");
            config.addDataSourceProperty("elideSetAutoCommits", "true");
        }
        defaultConfig(credentials, config);

        this.dataSource = new HikariDataSource(config);
    }

    private static void defaultConfig(final @NotNull MySQLCredentials credentials, final HikariConfig config) {
        if (credentials.ssl()) {
            config.addDataSourceProperty("useSSL", "true");
            config.addDataSourceProperty("requireSSL", "true");
            config.addDataSourceProperty("verifyServerCertificate", "true");
        } else {
            config.addDataSourceProperty("useSSL", "false");
            config.addDataSourceProperty("requireSSL", "false");
            config.addDataSourceProperty("verifyServerCertificate", "false");
        }

        config.setPassword(credentials.password());
        config.setUsername(credentials.username());
        config.addDataSourceProperty("databaseName", credentials.database()); // Set database here        //config.setDriverClassName(credentials.driver());
        // mysql datasource class name
        config.setDataSourceClassName("com.mysql.cj.jdbc.MysqlDataSource");

        for (Map.Entry<String, String> entry : credentials.dataSourceProperties().entrySet()) {
            config.addDataSourceProperty(entry.getKey(), entry.getValue());
        }

        config.setMinimumIdle(credentials.minimumIdle());
        config.setIdleTimeout(credentials.idleTimeout());
        config.setConnectionTimeout(credentials.connectionTimeout());
        config.setMaximumPoolSize(credentials.poolSize());
    }

    @Override
    public Connection getConnection() throws SQLException {
        return dataSource.getConnection();
    }

    @Override
    public void close() {
        dataSource.close();
    }
}
```