This will create a python virtual environment and install a development branch of home-assistant that uses the exo iaqualink-py branch instead of the regular release.

You need to have `uv` installed.


```bash
uv venv test-iaqualink -p 3.13
source test-iaqualink/bin/activate
uv pip install git+https://github.com/flz/home-assistant@exo
mkdir ./config
python3.13 -m homeassistant -c ./config/
```

Then go to https://localhost:8123/, set up this test home-assistant install and add the iaqualink integration from the UI.