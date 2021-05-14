## Importing careers
You can add a catalog of careers using a CSV file. Some samples can be found in the `docs` folder.

The `import_careers` command will import the indicated file in a new Term (it will ask you for the name):

    ```
    (env) $ ./manage.py import_careers docs/careers-ieti.csv 
    ```


## Importing enrolments
Similarly, a catalog of enrolments can be added to via a CSV file. Again, samples can be found in the `docs` folder/

The `import_enrolments` command will create and insert each enrolment represented in the CSV as a DB entry:
```
    (env) $ ./manage.py import_enrloments docs/alumnes-admesos.csv 
```

## Seeding grades
...
