# kosli-controls

Defines the cyber-dojo [Kosli](https://docs.kosli.com/) compliance
[controls](https://app.kosli.com/cyber-dojo/controls/) as code.

Each control is a JSON file in [controls/](controls/) describing its identifier,
name, description, and links. These files are the source of truth: edit a file
to change a control.

Adding a control takes two steps: add its JSON file, and add a matching
`bin/create-control` line to
[.github/workflows/main.yml](.github/workflows/main.yml). The workflow names
each file explicitly rather than globbing the directory, so a file on its own
is never applied.

On every push to `main`, a GitHub Action applies every listed control to Kosli,
creating any that do not yet exist and updating any that do. Re-running is safe:
the result always matches the JSON files.

Because an existing control is updated by PUT, a file's contents replace what
is live. A field left out or set to `null` is not "leave it alone" - so keep a
file matching the live definition except where a change is intended.
