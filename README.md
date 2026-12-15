[![make.fun · u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/honoka-citle/divisor-sum-128-big-numbers/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/honoka-citle/divisor-sum-128-big-numbers/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

# 128 Big Numbers Divisor Sum

Entry for the make.fun bounty
[128 Big Numbers Divisor Sum: Fastest Python](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063):
write sigma(X), the sum of all positive divisors, for up to 128
integers below 2^62.

`main.py` (Python 3.13, standard library only) trial-divides by the
primes below 1000, decides primality with a deterministic Miller-Rabin
test for 64-bit numbers, splits composites with Pollard's rho (Brent),
and builds sigma from the prime exponents.

## Run

Put one `<id>.in` file in the input directory and run:

    MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output python3 -P -s main.py

It writes `/output/<id>.out`, one divisor sum per line.
