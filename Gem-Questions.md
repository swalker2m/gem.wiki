# Gem Questions

## Error setting up

````
GRANT
psql:create.sql:1067: ERROR:  role "rnorris" does not exist
````

Not sure whether this is important.

## Toad Setup

Starting up Toad and connecting to schema "POSTGRES@LOCALHOST/GEM", but there appear to be no tables to browse, or else it is unclear how to see the schema. 

The cryptic `psql` commands do seem to work though so I'm led to believe the schema is actually defined:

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

## Warnings

We're skipping smart steps.

````
[warn] /Users/swalker/dev/gem/modules/db/src/main/scala/gem/dao/StepDao.scala:15: match may not be exhaustive.
[warn] It would fail on the following input: SmartStep(_, _)
[warn]       s match {
[warn]       ^
[warn] /Users/swalker/dev/gem/modules/db/src/main/scala/gem/dao/StepDao.scala:74: match may not be exhaustive.
[warn] It would fail on the following input: Smart
[warn]       stepType match {
[warn]       ^
[warn] there was one deprecation warning; re-run with -deprecation for details
[warn] there were 5 feature warnings; re-run with -feature for details
````

We definitely have to take into account smart steps, but we should also go ahead and make warnings stop the build since we're starting from scratch.

## Describeable

We lost the ability to query the properties of a step?

## Enums in DB

I can see clear benefits to defining enum elements in the database, but there are drawbacks as well.  I'm not totally comfortable with it yet.  For example, even the two sites have to be defined in the DB?  It definitely adds complexity.

Take a look at `F2Filter` as well.  It has a wavelength which is an `Option[Double]`.  What are the units?  We could define this with a more precise type if it were done in code presumably and have a natural place to hang other functions related to the type.  For example, whether a GMOS FPU is used for imaging, spectroscopy, IFU, NS, etc.  I guess in some cases you could define another type and associate a value in the definition of the item.  This is more complex though.

Another issue, though perhaps minor, is defining source code in the target directory.  As it stands you can't navigate to the source in Idea or even compile the code imported from SBT.  Maybe that can be fixed by rearranging where the generated code is written and making sure it is generated before launching Idea.  But in general all these kinds of things that go against the flow bring with them annoyances.  If the enumerated types were defined in code there wouldn't be any problem with this to solve.
