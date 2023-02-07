# Lab: SQL Practice

> Authors: Matt Brems & Jeff Hale

Querying data from a database is a very common skill in data science. Structured Query Language, abbreviated SQL, is one of the most common methods of pulling information from databases for further analysis.

In the context of the data science workflow, SQL is most commonly used when obtaining data, but can also be used for exploratory data analysis.

This lab involves analyzing the Iowa Liquor Sales database.

If you want to make and use a clean conda environment named _sql_ run the following lines in your terminal:

```
conda deactivate
conda create -n sql pandas jupyterlab sqlalchemy psycopg2
conda activate sql
jupyter lab

```


Alternative install for psycopg2 if the above install doesn't work for you:

`%pip install -U psycopg2-binary`
