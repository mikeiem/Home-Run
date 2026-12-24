# Home Run

**A realistic home run simulator.** Open it: https://mikeiem.github.io/Home-Run/

When a home run is announced, enter its exit velocity and launch angle, set the direction, and swing. Add the announced distance to see how close the simulator came.

- **All 30 big-league parks**, with the weather right now or at any past game's start time
- **Out in how many parks?** The same swing, tried in every park
- **Four cameras**, a side view, and playback from slow motion to 2× speed
- **Why it went that far:** the feet added or taken away by backspin, altitude, temperature, wind and more
- **300 swings at once:** how much the same hit varies from ball to ball, and its chance of leaving the park
- **11 real home runs** from 2021 Mariners games to replay

## How accurate is it?

On 2,730 home runs from the 2026 season that were not used for tuning, the average miss was 8.9 ft, and 92% were within 20 ft. Public data doesn't include a batted ball's spin, and no two baseballs have quite the same drag, so similar hits can land 40 ft apart.

## The physics

A fourth-order Runge–Kutta solver works out the flight in three dimensions, 100 steps a second: gravity, spin-dependent drag, Magnus lift from backspin and sidespin, spin decay, air density from temperature, pressure, humidity and altitude, wind with each stadium's shelter, and the Earth's rotation. Spin and drag values were tuned on public Statcast batted balls from 2021 and 2026. Fence shapes are close estimates, not surveyed.

One HTML file, no install. Press `?` for help.

Data: MLB Statcast batted balls, [Open-Meteo](https://open-meteo.com/) weather. Not affiliated with MLB or any team.
