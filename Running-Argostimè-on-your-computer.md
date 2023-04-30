Assuming you [forked the repository](https://github.com/m-rtijn/argostime/fork), you can
clone it on your own machine using the following command:
```shell
git clone git@github.com:<username>/argostime.git
cd argostime
```

Create a virtual environment and install the required packages:
```shell
python3 -m venv env
source env/bin/activate

pip install -r requirements.txt
pip install -r requirements_development.txt  # Needed if you want to run tests locally
```

You can now run the project using Flask. For development, you should turn on debug mode.
```shell
export FLASK_DEBUG=1
flask run -p 8000
```
You can now start developing on Argostimè using your favorite editor! Take a look at the
[open issues](https://github.com/m-rtijn/argostime/issues) for contribution ideas.

## Using a dump from a production database
A simple way to use production data while testing, is to dump a production database and importing this
dump to a sqlite3 database using the [mysql2sqlite](https://github.com/dumblob/mysql2sqlite) script.

Make sure your sqlite3 database file is in `./instance/test.db`.
