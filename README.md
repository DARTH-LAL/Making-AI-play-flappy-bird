# Making AI Play Flappy Bird

This is a Python Flappy Bird project that uses the NEAT algorithm to evolve birds that learn how to avoid the pipes.

## Run It

```bash
pip install -r requirements.txt
python Main.py
```

## Project Files

- `Main.py` runs the game and training loop.
- `BIRD_pygame.py` handles bird behavior.
- `BASE_PIPE_pygame.py` handles pipes and the ground.
- `config-feedforward.txt` stores the NEAT settings.
- `winner.pkl` stores the best trained genome.
- `images/` contains the game art.
