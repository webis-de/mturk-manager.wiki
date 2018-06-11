There are two different types of saved files for your MTurk Manager server. The database named `db.sqlite3` and stored in `<mturk_manager>/mturk/` holds all the necessary information and settings about your projects. The directory `<mturk_manager>/settings/` contains one config file for each project holding informations used by the integrated [Corpus-Viewer](https://github.com/webis-de/corpus-viewer).

If you want to change these locations put a file named `mturk_settings.ini` one directory **above** your `<mturk_manager>` directory. The file defines new paths for the database and the config files. An example for putting the save files on the same level as your `<mturk_manager>` directory can be found by opening the spoiler below.

<details>
<summary>Show example <code>mturk_settings.ini</code></summary>   
<pre>
[MTurk]
database = ../../database
settings-path = ../../new_settings
</pre>
</details>

If you already created some projects just copy the (potentially renamed) database and the config files into the specified locations. **Instead**, if you have not created any projects yet simply run the `setup.sh` again.