## Location
Configuration files are - on Linux - stored in `XDG_CONFIGHOME/rucola`, which is usually `~/.config/rucola`.

## Defaults
When installing rucola, a configuration file should be created in the location specified above, alongside the default .css and style files.

## Options

### File management
 - `vault_path` is the path to your default vault that will be used by rucola unless overwritten by a command line positional argument.
 - `file_types` lists all types of files to be indexed by rucola when opening a folder.
   Per default, this is set to `["markdown"]`, tracking files with the extions `.md`, `.markdown`, ...
   A full list of available file types can be found [here](https://docs.rs/ignore/latest/src/ignore/default_types.rs.html).
   It is currently not possible to define your own file types.
 - `default_extension` is the extension appended to notes created by rucola, `.md` by default.

### Looks
 - `theme` is the name of the `.toml`-theme file to configure rucola's visual appearance.
 - `stats_show` is set to `Both` by default and configures which statistics blocks are shown at which time on the select screen.
   It can have one of three values:
   - `Both`: Both global and local stats are always shown.
   - `Local`: Only local stats are shown always, global stats are shown never.
     Note that you can still see the same values as global stats when using an empty filter.
   - `Relevant`: When you have no filter set, the global stats are shown.
     Otherwise, local stats are shown.
     This setting therefore avoids showing duplicating stats at all times.

### External programs
 - `editor` configures the command to edit your notes.
   This is a list of string, containg the programm in the first position and all arguments in the further entries, wherby `%p` will be replaced by the path of the note to be openend.
   For example, if you want to run `my_editor --theme <cool-theme> --path <note_path>`, put `["my_editor", "--theme", "<cool-theme>", "--path", "%p"]`.
   If unconfigured, tries to use your `EDITOR` environment variable or system default application.
 - `viewer` configures the command for your HTML viewing application, see `editor` for details.
   I use `["firefox", "-P", "<my note profile>", "%p"]` to open the file in a firefox instance with a specific, minimal profile.
   If unconfigured, tries to use your systems default application for HTML files.

### HTML conversion

 - `enable_html` is set to `true` by default, causing all your notes to be converted to HTML files on program start and for those HTMLs to be continuously kept up-to-date in case of file changes.
   Set to `false` to never create HTMLs in the background.
   HTMLs can still be created by choosing the view option on a single file, in which case this file - and only this file, in particular none of the files linked from it - will be converted.
 - `katex` is set to `true` by default, but can be set to `false` to never prepend a KaTeX preamble to HTML files. While set to `true`, the preamble is only appended if math blocks (delimited by `$...$` and `$$...$$` are detected).
 - `math_replacments` is a vector of pairs of strings.
   In math mode, every appearance of the first string will be replaced by the second one.
   The default replaces `field` with `mathbb` and `lieagl` with `mathfrak` as an example for the TOML syntax and the general idea of using semantically valuable string replacements to make your LaTeX code clearer.
 - `css` is the name of your css style sheet (in your rucola config folder).
   The `.css` file extension can be omitted.
   If not set, no css file will be added to your HTML files.
 - `html_prepend` can contain any text you want to prepend to all your HTML files in addition to the katex, css and title tags/scripts.