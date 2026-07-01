Rucola requires three configuation files:
 - `config.toml`: The main TOML configuration file. See below for its entries.
 - `<style>.toml`: A TOML style file to customize the appearance of rucola itself. The exact name is given in `config.toml`. See [[Style]] for its entries.
 - `<cssstyle>.css`: A CSS style file to customize the appearance of the HTML files created when converting markdown notes.

## Defaults
One default config file, 2 TOML style files (light & dark theme) and 2 CSS style files (light & dark theme) can be found in this repository's [`default_config`](https://github.com/Linus-Mussmaecher/rucola/tree/main/default-config) folder. 
These files should be installed on your system by any install method into rucola's default config folder, which should be:

 - `~/.config/rucola` on Linux
 - `C:\Users\<User>\AppData\Roaming\rucola` on Windows
 - `/Users/<User>/Library/Application Support/rs.rucola` on MacOS

On update or reinstall, already existing files will not be replaced.

## Options
This describes the options in the main `config.toml` file.

### File management
 - `vault_path` is the path to your default root path to open on launch. All notes in this folder will be indexed and shown in the initial [[Select Screen]]. Can be overridden with a positional argument.
 - `file_types` lists all types of files to be indexed by rucola when opening a folder.
   Per default, this is set to `["markdown"]`, tracking files with the extions `.md`, `.markdown`, ...
   A full list of available file types can be found [here](https://docs.rs/ignore/latest/src/ignore/default_types.rs.html).
   It is currently not possible to define your own file types.
   Note that your files still need to contain valid markdown or at least plaintext to be parsed, even with a differing extension.
 - `default_extension` is the default extension to append to newly created notes, `.md` by default.
 - `cache_index`: By default, rucola re-indexes your entire vault on every launch.
   When this option is turned on, rucola will save a cache of its internal index to a file when you quit the program and re-load it when you start the program.
   The index file is saved in `<vault_path>/rucola_index.toml`.

   *WARNING 1*: Quitting rucola through an external method (e.g. terminating the process, closing the terminal window) will result in your index not being saved. You index will be out of sync on the next launch.

   *WARNING 2*: With this option turned on, rucola will not notice any changes to your vault you make while it is closed (changing files, creating files, deleting files). Doing so will result in your index being out of sync on the next launch.

   *WARNING 3*: Warning 2 also means that when using rucola on multiple machines, you should transfer your cache file every time. Otherwise, your index will be out of sync whenever you switch machines.
   If you index is out sync, you can fix it by deleting any existing index cache files and re-launching rucola, triggering a re-index.
- `enable_git`: By default, rucola shows some basic information about the current git repository on the [[Select Screen]]. Setting this option to `false` disables this, which might increase performance in large repositories.

### Looks
 - `theme` specifies the name of .toml file that contains information about the look and colors of rucola. This file has to be contained in the config folder desribed in the initial paragraph. This option can be overridden by passing the `-s` flag along with another file name to the application. See [[Style]] for more information.
 - `stats_show` specifies which statistics to show on the [[Select Screen]].
   It can have one of three values:
   - `Both`:  Always show both local and global stats.
   - `Local`: Always show only local stats.
     Note that you can still see the same values as global stats when using an empty filter.
   - `Relevant`: Show global stats if there is no filter applied and local if there is.
     This setting therefore avoids showing duplicating stats at all times.
- `column_config` specifies the columns to show in the select screen and the names that are displayed.
  It is a list of pair, where the first entry is the name to be displayed and also determines the size of the column (except for the 'name' column, which will always fill the rest of the screen).
  The second entry is the type of column. Valid options are "Shuffle", "Name", "Words", "Chars", "GlobalOutLinks", "LocalOutLinks", "GlobalInLinks", "LocalInLinks", "Score", "Broken", "LastModified".
  The 'Shuffle' option does not display anything and only exist to be a sorting mode later.
  The 'Score' option will display '0' unless a filter is active.
  Columns can be made wider by adding spaces to their names. In particular, the "LastModified" column will require 4 characters to show year, 10 to show year-month-day and 16 characters to also show the time of the last modification.
  An example would be
  ```toml
  select_columns = [
     ["Name", "Name"],
     ["   Words", "Words"],
     ["   Chars", "Chars"],
     ["GlobalOut", "GlobalOutLinks"],
     ["LocalOut", "LocalOutLinks"],
     ["GlobalIn", "GlobalInLinks"],
     ["LocalIn", "LocalInLinks"],
   ]
   ```
   which corresponds to the default before update 0.9.0.



### Filtering and Sorting
 - `tag_match` sets the default behavior for tag matching, either `"Exact"` or `"Prefix"` as described in [[Select Screen#Filter]].
 - `default_sorting` sets the default sorting criterion for the [[Select Screen]] on program start and when clearing a filter. Possible options are `"Shuffle"`, `"Name"`, `"Words"`, `"Chars"`, `"GlobalOutLinks"`,`"LocalOutLinks"`, `"GlobalInLinks"`, `"LocalInLinks"`, `"Score"`, `"Broken"`, `"LastModified"`. The options `"Score"` generally does not make sense when a filter is not active.
 - `default_sorting_asc` sets the default sorting direction for the [[Select Screen]] on program start and when clearing a filter.

### External programs
 - `editor` configures the command to edit your notes.
   This is a list of strings.
   The first entry will be treated as an application name, all further entries represent arguments to that command. The special argument `%p` will be replaced by the path of the note to be opened.
   Note that splitting the arguments into multiple entries is _not optional_, so `["helix",  "-v", "%p"]` will work while `["helix -v", "%p"]` will not.
   If this value is not set, rucola tries to use your `$EDITOR` environment variable or find a system default application (using `xdg-open` on Linux, `open` on Mac and `start` on Windows, see the [open crate](https://github.com/Byron/open-rs)). 
 - `viewer` configures the command for your HTML viewing application.
   The first entry will be treated as an application name, all further entries represent arguments to that command. The special argument `%p` will be replaced by the path of the note whose HTML is to be opened.
   Similar to `editor`, splitting arguments into multiple entries is _not optional_.
   If this is not set, rucola tries to use your systems default application for HTML files, using the same process as described above.
 - `viewer_type` configures the file opened by your primary viewer, either `Html` or `Markdown`. If not set, defaults to `Html`. This allows you to view files in a dedicated markdown viewer instead of compiling to HTML first.
 - `secondary_viewer` works like `viewer`, but sets a secondary viewer triggered with `V` instead of `v`. If not set, both keys will trigger the primary viewer instead.
 - `secondary_viewer_type` works like `viewer_type` except for the secondary viewer.

> [!TIP]
> For some inspiration and useful tricks such as opening notes in an existing editor instance, take a look at the examples provided in [[External Applications]].

### HTML conversion
 - `enable_html` is set to `true` by default.
    When enabled, HTML versions of your files will be created and updated on launch and continuously in the background.
    Set this to false if you do not want to use the view-as-HTML-feature, shutting down all automatic creation of HTML files.
    In this case, you can still open single HTMLs (which will be created on demand), but no follow links in those files.
 - `css` is the name of your css style sheet, which has to be located in your rucola config folder.
   The `.css` file extension can be omitted.
   If not set, no css file will be added to your HTML files.
 - `katex` is set to `true` by default, but can be set to `false` to never prepend a KaTeX preamble to HTML files. 
   If set to true, KaTeX-headers are appended to all files in which math (delimited by single or double $-signs) was detected, causing this math to be rendered as LaTeX.
 - `math_replacments` is a map from strings to strings, respectively the name and value of a [KaTeX macro](https://katex.org/docs/options.html), only in TOML instead of JSON format. This allows you to use small LaTeX convenience macros, such as replacing `$\field{R}$` with `$\mathbb{R}$` or similar. See [[HTML conversion]] for more details .
 - `html_prepend` can contain any text you want to prepend to all your HTML files in addition to the KaTeX, css and title.

> [!IMPORTANT]
> If you do not wish for rucola to continuously create HTML files of your notes, remember to set `enable_html` to `false`.

### Diary
The diary table contains three options to configure the daily diary note:
- `enabled` configures whether to show the option to create a daily note in the [[Select Screen]].
- `title_format` sets the title of the daily note.
  [Valid Date Strings](https://docs.rs/chrono/latest/chrono/format/strftime/index.html) in this title will be replaced by the [chrono](https://docs.rs/chrono/latest/chrono/index.html) crate. Some examples:
  ```
  title_format = "Diary %d %B, %Y"        # Diary 19 May, 2026
  title_format = "%Y-%m-%d"               # 2026-05-19
  title_format = "daily-note-%d.%m.%Y.md" # Daily note for 19.05.2026
  title_format = "%F"                     # 2026-05-19
  title_format = "%F.txt"                 # 2026-05-19 with file extension `.txt`
  title_format = "diary/%F"               # 2026-05-19 in subfolder diary
  ```
- `initial_content`: The initial content for the newly created diary note.
  Can contain newlines, or use triple quotation mark to use a multi-line string.