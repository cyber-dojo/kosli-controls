# kosli-controls

Defines the cyber-dojo [Kosli](https://docs.kosli.com/) compliance
[controls](https://app.kosli.com/cyber-dojo/controls/) as code.

Each control is a JSON file in [controls/](controls/) describing its identifier,
name, description, and links. These files are the source of truth: edit a file
to change a control, add a file to add a control.

On every push to `main`, a GitHub Action applies every control to Kosli,
creating any that do not yet exist and updating any that do. Re-running is safe:
the result always matches the JSON files.
