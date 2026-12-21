# open-budget-planner

Track expenses against named budget envelopes.

## Run and test

Use a clean checkout. CI runs the same commands.

```sh
python -m unittest -v
```

## Example

Run `python app.py` with Python 3.12 from a fresh working directory. Commands use shell-style quoting. Enter one per line.

`limit CATEGORY AMOUNT | spend CATEGORY AMOUNT | left CATEGORY`

```text
limit books 500
spend books 125
left books
show
backup
quit
```

Expected last application result before show — `375`. Restart in the same folder to reopen `open-budget-planner.json`. Use `backup` to replace the previous snapshot, then `restore` to replace current state with that snapshot. Restore only trusted local files.

## Limitations

Whole minor units in one currency. Negative remaining balances indicate overspend. One local writer. State and backup are plaintext. Keep private data and credentials out of both files.

[Contribute](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)
