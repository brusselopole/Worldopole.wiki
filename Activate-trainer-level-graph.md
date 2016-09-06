# Activate trainer level graph
To activate the trainer level graph in gym page you have to add `-gi` to your PokemonGo-Map worker:
```
python runserver.py -gi
```
**Or** add the following to your PokemonGo-Map config.ini:
```
gym-info: true            # enables detailed gym info collection (default false)
```

### Dedicated gym/pokestop worker
You can also run a special gym/pokestop worker because the range for gyms/pokestops is 900m instead of 70m (for pokemon).
This means PokemonGo-Map with -np (no pokemon) option will scan every 900m instead of every 70m.
So you are able to scan gyms and pokestops for a much larger area with less accounts.

* Note: You shouldn't go lower than -sd 30 (scan delay) because with 900m step distance accounts would teleport too much with lower scan delays.
* Note: Be careful the area for the same -st (step limit) is way larger because of the 900m distance.

Run it like this:
```
python runserver-py -sn Gymscanner -np -ns -sd 30 -gi -mf 100 -ari 300 -l "XX.XX,XX.XX" -st XX -a ptc -u XXXX -p XXXX
```