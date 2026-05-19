Note:  You need to have `uv` installed.

## To test using the CLI tool

iaqualink-py now comes with an optional cli tool that can help you validate at least a few things without having to touch your Home Assistant installation

Use the following command to get a list of devices from your account, you will need to create a `~/.config/iaqualink/config.yaml` file or pass --username and --password as arguments.

```bash
uvx --from "iaqualink[cli] @ git+https://github.com/flz/iaqualink-py.git@<branch>" iaqualink --debug status
```

To capture all requests/responses in a file (feel free to share them so I can include in a regression suite!), use this:

```bash
uvx --from "iaqualink[cli] @ git+https://github.com/flz/iaqualink-py.git@<branch>" iaqualink --capture iaqualink.jsonl status
jq -C '.' iaqualink.jsonl | less -R  # to inspect the log file
```

See all available commands using --help.

If you want to install the tool and be able to make changes:

```bash
uv tool install "iaqualink[cli] @ git+https://github.com/flz/iaqualink-py.git@<branch>"
```

## To test using Home Assistant

This will create a python virtual environment and install a development branch of home-assistant that uses the <branch> iaqualink-py branch instead of the regular release.

```bash
uv venv test-iaqualink -p 3.14
source test-iaqualink/bin/activate
uv pip install git+https://github.com/flz/home-assistant@<branch>
mkdir ./config
python3.14 -m homeassistant -c ./config/
```

Then go to https://localhost:8123/, set up this test home-assistant install and add the iaqualink integration from the UI.
