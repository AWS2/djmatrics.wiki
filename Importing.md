## Importing careers
You can add a catalog of careers using a CSV file. Some samples can be found in the `docs` folder.

The `import_careers` command will import the indicated file in a new Term (it will ask you for the name):

```
     (env) $ ./manage.py import_careers docs/careers-ieti.csv 
```

## Importing enrolments
Similarly, a catalog of enrolments can be added via a CSV file. Again, samples can be found in the `docs` folder/

The `import_enrolments` command will create and insert each enrolment represented in the CSV as a DB entry:
```
    (env) $ ./manage.py import_enrolments docs/assignacio.csv 
```

## Importing personal data
Personal data can be imported via CSV file:

The `import_enrolments` command will create and insert each enrolment represented in the CSV as a DB entry:
```
    (env) $ ./manage.py import_personal_data docs/dades_personals.csv
```

## Creating related users
To log in the app you need a User object related to the Enrolment. It can be easily generated using:
```
    (env) $ ./manage.py create_users
```
You can also delete the users with
```
    (env) $ ./manage.py delete_users
```

## Seeding grades
...
