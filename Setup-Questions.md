# Setup Questions

## Error setting up

````
GRANT
psql:create.sql:1067: ERROR:  role "rnorris" does not exist
````

Not sure whether this is important.

## Toad Setup

Starting up Toad and connecting to schema "POSTGRES@LOCALHOST/GEM", but there appear to be no tables to browse, or else it is unclear how to see the schema. 

The cryptic `psql` commands do seem to work though so I'm lead to believe the schema is actually defined:

````
1$ psql -U postgres -d gem
psql (9.5.4)
Type "help" for help.

gem=# \dp
                                  Access privileges
 Schema |      Name       | Type  | Access privileges | Column privileges | Policies 
--------+-----------------+-------+-------------------+-------------------+----------
 public | e_f2_disperser  | table |                   |                   | 
 public | e_f2_filter     | table |                   |                   | 
 public | e_f2_fpunit     | table |                   |                   | 
 public | e_f2_lyot_wheel | table |                   |                   | 
 public | e_gcal_filter   | table |                   |                   | 
 public | e_gcal_lamp     | table |                   |                   | 
 public | e_instrument    | table |                   |                   | 
 public | e_program_type  | table |                   |                   | 
 public | e_site          | table |                   |                   | 
 public | e_template      | table |                   |                   | 
 public | observation     | table |                   |                   | 
 public | program         | table |                   |                   | 
 public | semester        | table |                   |                   | 
 public | step            | table |                   |                   | 
 public | step_bias       | table |                   |                   | 
 public | step_dark       | table |                   |                   | 
 public | step_f2         | table |                   |                   | 
 public | step_gcal       | table |                   |                   | 
 public | step_science    | table |                   |                   | 
(19 rows)
````