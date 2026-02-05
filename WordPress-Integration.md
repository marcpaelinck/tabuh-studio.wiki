## Create a plugin
## WordPress database
* use global variable $wpdb for all database commands.
* All tables need to be created using $wpdb, otherwise queries will not be executed. The reason is that WordPress registers metadata information about each table. If no metadata is found for a table, $wpdb will not perform update queries on that table. See https://developer.wordpress.org/plugins/creating-tables-with-plugins/
