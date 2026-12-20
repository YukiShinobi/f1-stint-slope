# Tyre degradation by stint

How quickly did lap time change across a single tyre stint?

Set clean to 0 on traffic or pit laps. The median of pairwise slopes (Theil–Sen) limits the effect of isolated spikes. Ages count from the first lap on the set and may have gaps. A positive slope means slowing. Fuel load, track evolution and pace management remain confounders.

## Try it

Use Python 3.10 or later. All calculations run locally with the standard library.

```sh
python stint_slope.py
python stint_slope.py example.csv
python -m unittest -v
```

Copy [example.csv](example.csv) to try another scenario. Pass its path as the first argument.
The parser accepts UTF-8 CSV, ignores extra named columns and rejects duplicate headers,
missing measurements and non-finite numbers. Input errors go to stderr with exit code 2.

## Input

| Column | Accepted values |
| --- | --- |
| `age_laps` | integer starting at 1 |
| `lap_s` | positive number |
| `clean` | 0 or 1 |

## Example result

```json
{
  "clean_laps": 5,
  "seconds_per_lap": 0.2,
  "fitted_first_lap_s": 88.4
}
```

The example uses synthetic data. This independent F1 engineering exercise makes no claim about an actual team or race.
