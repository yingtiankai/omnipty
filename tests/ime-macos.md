# macOS IME smoke test

Use the macOS Pinyin input source. These checks require a real graphical session;
unit tests do not exercise AppKit or the system candidate window.

- At a shell prompt, compose `nihao` and choose `你好`. No pinyin should reach
  the shell before confirmation; the Chinese text should appear once. Enter
  confirming a candidate must not also run the command.
- Repeat in vim insert mode and inside tmux. Confirm ordinary English, arrow
  keys, Ctrl-C, key repeat, and Option-as-Meta still work.
- Cancel a composition with Escape and with backspace until it is empty.
  Neither cancellation should send text or a deletion to the shell.
- While composing, change panes/tabs or open a dialog. No unfinished text
  should appear in the destination. With broadcast enabled, only confirmed
  text should appear in the other panes.
- Compose near the pane's right/bottom edge, resize, split, and change font
  size. The preedit and candidate window should follow the visible caret.
- Type `阿里云` and mixed ASCII/Chinese, then move the cursor left and right.
  Text must stay aligned with the cell grid, with no growing gap before the
  cursor and no displaced duplicate character under a block cursor.
- With Braille rendered by a fallback font, print a row of `⣿` followed by
  `|`. On the next row print the same number of ASCII cells followed by
  `|`. The bars should line up.
- Enter Chinese in file create/rename/move prompts,
  startup commands, the command palette, file finder, navigator, command
  history, and file-tree filtering. Confirm searches/filters refresh.
- In terminal search and copy-mode `/` or `?` search, compose a Chinese word
  from the output. Candidate Enter/Escape should not accept/dismiss the
  search; paste must go to the query, never the shell.
- Replace a selection containing Chinese and emoji with a composition.
  Confirm the replacement and cancel it in separate runs; cancellation on
  focus loss should restore the original text and selection.
- In Codex, type two lines with Shift+Enter between them: no message should
  be sent until plain Enter. Also check Alt+Enter and Ctrl-J, and paste a
  multiline Chinese draft; pasting must not submit it.
- While selecting an IME candidate in Codex, Enter must only confirm the
  candidate, not send a message. Shift+Enter after confirmation inserts a newline.
- Check plain Enter, Ctrl-C, Ctrl-D, Tab, Shift-Tab, and modified F1–F12 in
  a shell, vim, and tmux. Ctrl+Tab must still switch the app's tabs. Legacy
  applications may need a binding for CSI-u modified Enter; no complete Kitty
  keyboard-protocol support is advertised by these changes.
- In a raw input probe, Ctrl+/ must produce `0x1f` (the same as Ctrl+_),
  not `0x7f`. Ctrl+? and Backspace must still produce `0x7f`, and ordinary
  `/` and `?` must remain printable. Repeat in an alternate-screen TUI;
  Ctrl+/ should invoke the application's binding rather than delete text.

## Titles and layout

- With shell title hooks disabled, run `printf '\033]2;中文项目\007'`.
  The tab and its drag preview should show `中文项目`, even with a foreground
  program running. OSC 0 and ST-terminated titles should work too. An empty
  title (`printf '\033]2;\007'`) clears the override. With command tracking
  on, run `sleep 5`: the tab should show `sleep 5` while it runs, then `zsh`
  at the prompt. With command tracking off, the running title should be
  `sleep`. Previously saved custom titles and preview titles still take precedence.
- In the first workspace's first tab, `cd ~/Desktop/omnipty`: its label should
  be `1 - omnipty` and the tree should show that directory. Switch to another
  tab and `cd` there; neither should change. In the first tab, `cd` or focus a
  different split; both should follow it, including cwd changes in the
  background. Move another tab to the top or close the first one while a
  later tab is active; both should follow the new first tab. Switch workspaces
  and check the tree follows each workspace's first tab. Numbering follows list
  order; Go To, delete confirmation, and startup-command headings use the same labels.
- File → New Workspace and the panel's `a` key should create a workspace
  without a name prompt. Workspace rename must be absent from the context
  menu, palette, and `r` binding. Pinned names/layouts on disk must be preserved.
- The terminal should extend to the bottom with no reserved status-bar gap;
  toasts sit 8 px from the bottom. View and the command palette must have no
  status-bar toggle. Old `[status_bar]` settings, including `enabled = true`
  and either position, must not restore the bar or cause a config error.
  Broadcast pane borders and copy-mode labels still work.
- Run `sleep 5`: the spinner to the left of the tab title should animate even
  without terminal output, then disappear on completion. Repeat with Ctrl-C.
  In a split, switch away from the running pane: the tab should keep spinning
  until that pane returns to the prompt. Idle titles have no indicator.
  Run `printf '\033]2;⠋ build\007'; sleep 2; printf '\033]2;\007'; sleep 5`:
  the OSC title should show only its own symbol, and the tab spinner should
  resume when the title clears while the command is still running.
- There should be no `+ New Tab` row, tab close button, or `Workspaces` header with a plus.
  Check `cmd-t`, `cmd-w` (last pane closes the tab), numbered shortcuts
  (`cmd-1` through `cmd-9`), and Ctrl+Tab. Workspace numbers, command history,
  failure flashes, and desktop notifications should be unchanged.
- Workspace rows have no close button. Right-click → Delete and the panel's
  `d` key should ask for confirmation before deleting a workspace. Repeat
  for a file in the tree. Enter and Escape must not delete; only `y` confirms.
  After a mouse-opened confirmation closes, typing should reach the terminal.
- All workspaces show their indented tabs and stay expanded when switching.
  Click a tab in an inactive workspace to switch to it directly. Drag tabs
  within one workspace to reorder them; drops between workspaces do nothing.
  Each workspace should retain its tab order and selection. With enough tabs
  to overflow the panel, keyboard tab switches should reveal the active tab,
  and the workspace panel's up/down keys should still reveal the selected
  workspace row.
- Old `tabs.enabled` and `tabs.show_numbers` settings must load without hiding
  tabs or restoring numbers. There is no separate tab-visibility toggle.
  Closing the drawer must not bring back the top tab bar; tab shortcuts
  still work with the drawer hidden.
- Double-clicking a tab should only select it. The File menu and command
  palette must not offer tab rename, and `ctrl-w ,` must not open a prompt.
  Hover a tab while its terminal redraws: the pointer should stay an arrow.

## Drawer, command markers, and updates

- The file tree should start with file entries, not the root directory name.
  Right-click below the entries to open the root menu. Manual reveals still
  work. With `tree.follow_cwd = false`, the tree no longer follows the first
  tab, but the workspace label still does.
- With a shell prompt open, click directories, files, blank sidebar space,
  workspaces, and tabs, then type without clicking the terminal. The text
  should reach the current terminal. Repeat after right-clicking or resizing
  the drawer, and after using a keyboard shortcut to focus either panel.
  The navigation shortcuts and explicit filter/name prompts should still work.
  The neutral divider must stay in place with no blue focus line.
- Run successful, failed, and long-running commands, then scroll through their
  output. No command dots should appear at the terminal's right edge. Cmd+R
  history, prompt navigation, failure flashes, and desktop notifications should
  still work according to their existing settings.
- In an installed release build, confirm there is no update pill or update menu
  or palette action, including after launch with old update downloads present.
  There must be no startup/periodic release check, download, install, or
  version-change toast. Existing update-cache files must remain untouched.
  Help → What's New must still open the bundled changelog, and ordinary config,
  keymap, and crash-report notices must still work.

## Pane focus and full-screen copy mode

- Focus a single pane with the drawer open, switch between split panes, and
  zoom a pane. No ordinary blue focus border should appear, and the content
  must not shift on focus changes. Split dividers, inactive-pane dimming,
  broadcast red borders, failure flashes, and configured SSH-host borders remain.
- In a full-screen TUI (vim, less, or Codex's alternate-screen mode), press
  `cmd-shift-v` or `ctrl-w [` to enter OmniPTY copy mode. Check `hjkl`, `v`/`V`,
  `y`/`yy`, and `/`/`?` searches including Chinese. A yank should clear the
  selection and return to vi normal mode (`COPY`), not pass input to the TUI.
  `q` exits copy mode; Escape first clears a selection, then leaves copy mode.
- In vi mode with both English and Chinese input sources, press `?` (Shift+/):
  the search bar must open with a `?` prefix, even with full-width punctuation
  enabled. Search for a word occurring above and below the vi cursor; `?` must
  find the older/upper match and `/` the newer/lower one. Confirm with Enter,
  then check `n` follows that direction and `N` reverses it. Repeat in visual
  mode and an alternate-screen TUI. No opening `?` or `/` should be inserted
  into the query or sent to the program, and Chinese query composition must
  still work. Ordinary `?`, Ctrl+?, and Ctrl+/ outside vi mode are unchanged.
- In primary scrollback, press Ctrl+Y / Ctrl+E in vi normal, `v`, `V`, and
  Ctrl+V visual modes: the viewport must move up / down exactly one line.
  Try `3` then either chord and hold a chord for key repeat. The vi cursor
  must stay on the same text until an edge pushes it, with the visual
  selection following the cursor. At the oldest/live end, scrolling must clamp
  without exiting vi mode. In an alternate screen with no scrollback the view
  must stay put, and neither key may reach the TUI. After leaving copy mode,
  Ctrl+Y / Ctrl+E must again reach the shell/program normally. `/` and `?`
  search-field input must keep its existing behavior.
- With mouse reporting enabled in the TUI, clicks and drags should select text
  locally in copy mode, and wheel/trackpad scrolling must not send mouse reports
  or arrow keys to the TUI. Keyboard input and paste must not reach it either.
  Mouse/scroll reporting should resume after leaving copy mode.
- Repeat with the macOS window in native full screen and with a zoomed pane.
  The alternate screen has only its current grid, not the shell's scrollback;
  application redraws can still change that grid while copy mode is active.
- Select Chinese text with `v`, `V`, and Ctrl+V, then copy using `y`, Enter,
  and Cmd+C in separate runs. The clipboard should receive the text once, the
  selection should disappear, and `hjkl` should still move the vi cursor at
  the same scroll position. Repeat `yy` and consecutive selections/yanks in
  both primary scrollback and a full-screen TUI. Plain mouse copying and
  copying a search-field selection should retain their previous behavior.
- After copying, verify that `q`, `i`, `a`, Ctrl+C, Ctrl+[, Escape with no
  selection, and the copy-mode toggle still return input to the application.

## Main-process exits

- At a shell prompt, run `false`, confirm the prompt returns, then press Ctrl+D.
  The pane should close even if the shell exits with status 1. Repeat with
  `exit 0`, `exit 1`, `exit 130`, and `exit 255`, including panes launched with
  `omnipty -e /bin/sh -c 'exit 1'`.
- Exit a background pane/tab: only that pane/tab should close, without closing
  another workspace or stealing its focus. Check split panes and both
  `tabs.close_last` settings when the exiting pane is the last one in a tab.
- In a disposable shell pane, `kill -TERM $$` must leave the diagnostic screen.
  A missing `-e` executable must also keep its launch-failure screen. Enter
  should restart the session; Cmd+W should still close it manually.
- An ordinary failed command or Codex run inside a live shell must return to
  the shell, not close the pane. Startup-command `on_exit` policies are unchanged.
