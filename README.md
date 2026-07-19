# Tank Siege

A local 2-player tank battle built with Pygame. Two tanks face off on a
single screen and drive toward each other.

## Controls

| Player | Move left | Move right |
|---|---|---|
| Player 1 (right side) | ← | → |
| Player 2 (left side) | A | D |

## Files

| File | What it is |
|---|---|
| `main.py` | Current game: tank movement + collision detection |
| `review.py` | Work-in-progress version — adds bullet firing (SPACE) for Player 1 |

`review.py` is ahead of `main.py` in features but not yet merged back in.

## Requirements

```
pip install pygame
```

## Run

```
python main.py
```

## Roadmap

- [ ] Merge Player 1's bullet-firing from `review.py` into `main.py`
- [ ] Add bullet firing for Player 2 (`bullet_2.png` is already in the repo, unused)
- [ ] Add health/hit detection beyond the current collision print
