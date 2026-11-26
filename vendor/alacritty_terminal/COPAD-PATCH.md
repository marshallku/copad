# alacritty_terminal 0.26.0 + copad patches

The `src/` of the crates.io `alacritty_terminal 0.26.0` release, wired in through `[patch.crates-io]` in the
workspace `Cargo.toml`. The `tests/` directory (46 MB of ref fixtures) was not copied. Every change is
marked "copad patch" in the source.

## Keyboard-stack eviction (decisions #164)

```diff
 // src/term/mod.rs, Handler::push_keyboard_mode
 if self.keyboard_mode_stack.len() >= KEYBOARD_MODE_STACK_MAX_DEPTH {
-    let removed = self.title_stack.remove(0);
+    let removed = self.keyboard_mode_stack.remove(0);
```

0.26.0 evicts from the wrong stack, so the 4097th `CSI > flags u` without a pop panics the pane's I/O thread (an
empty title stack). Fixed upstream, unreleased.

## kitty graphics protocol (decisions #189)

- `term/cell.rs`: `CellExtra.graphics` — the image fragments a cell shows (`GraphicCell`, `GraphicImage`), with
  `Cell::graphics` / `add_graphic` / `remove_graphics`. A cell holding one is not "empty", and dropping the
  other extras keeps the allocation while a fragment is left.
- `term/mod.rs`: `Term::set_apc_handler` (called with every APC string the patched vte parser dispatches, in
  stream order), `Handler::cell_size_pixels` for `CSI 16 t` (answered through `TextAreaSizeRequest`), public
  `mark_fully_damaged`, `scroll_region`, `inactive_grid_mut` and `grids_mut`.
- `term/mod.rs`: DA1 answers `ESC [ ? 62 ; 22 c` (VT220 + ANSI colour, as ghostty and xterm) instead of `?6c`:
  kitten only accepts a DA1 reply longer than three bytes as the end of its graphics probe.

## Smaller row cache (decisions #195)

`grid/storage.rs`: `MAX_CACHE_SIZE` 1 000 → 64. Growing a grid (a resize after creation, history
filling up) reserved at least 1 000 full-width rows and kept that many spare after shrinking.

The graphics logic itself lives in `copad-graphics`. These patches are copad's own, so this
directory stays when upstream releases the keyboard fix.

## Removing inherited variables

`tty/mod.rs`: `Options::env_remove`; `tty/unix.rs` calls `Command::env_remove` for each before applying `env`.
`env` can only add, so an app embedding copad-term (AIDE) couldn't keep its own `TMUX` or another terminal's
identity out of the shell without changing its own process environment (`copad_term_create_env`).

## Colour queries answer the program's own colour (decisions #211)

`term/mod.rs`, `Handler::dynamic_color_sequence`: an OSC 4/10/11/12 query for a colour the program set
itself is answered at once with `Event::PtyWrite`; only an unset one still sends `Event::ColorRequest`.
The host answering `ColorRequest` runs under the term lock and can't read `Term::colors`, so it could only
answer from its theme, and a query after an OSC 11 change got the theme's colour back.

## Shell integration marks on rows (OSC 133)

- `grid/row.rs`: `Row::marks` (`RowMarks`: prompt, command, output, end with its exit status), cleared by
  `Row::reset`, so a row recycled at the bottom or erased (ED, `3J`) carries none.
- `term/mod.rs`: `Handler::semantic_mark` sets the mark on the cursor's row.
- `grid/storage.rs`: `Storage::swap` uses `slice::swap`. Upstream copied a row as exactly four machine words
  (debug-asserted only), which `Row::marks` makes wrong.
- `grid/resize.rs`: reflowing to more columns merges the marks of a row pulled up whole into the row it
  joins; reflowing to fewer leaves them on the first piece of the wrapped line.

Marks live on rows, not as line numbers, because a resize reflows the rows: a line number taken before
it names another row after (a host counting rows pushed into history, as AIDE's server does by watching
the handler's calls, has to start its numbering again at each resize), while a row's marks move with it.
The grid itself gives no event when a full history drops its oldest row. AIDE's terminal server and its
Mac client (copad-term `copad_term_marks`) run this grid, so each reads the marks off its own rows.
