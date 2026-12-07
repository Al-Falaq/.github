<p align="center">
  <img src="https://raw.githubusercontent.com/Al-Falaq/al-falaq/main/al-falaq-logo.png" alt="al-falaq" width="160">
</p>

# Al-Falaq

**Islamic astronomy for PHP — offline, deterministic, and dependency-free.**

Al-Falaq builds tools that compute Islamic astronomical facts locally and explainably: prayer times, Qibla direction, Sunnah markers, crescent visibility, and Hijri dates. Everything is derived from the inputs you pass — no network calls, no framework coupling, and no hidden reads of the clock.

## Projects

| Project | Description | Install |
|---|---|---|
| [al-falaq/al-falaq](https://github.com/Al-Falaq/al-falaq) | Core PHP 8.2+ library. Zero runtime dependencies; the astronomy engine behind everything else. | `composer require al-falaq/al-falaq` |
| [al-falaq/al-falaq-laravel](https://github.com/Al-Falaq/al-falaq-laravel) | Laravel bridge: typed config, container bindings, and an edge clock seam. A thin adapter over the core. | `composer require al-falaq/laravel` |
| [Documentation](https://al-falaq.github.io/al-falaq/) | User guides, API reference, citations, and contributor docs. | — |

Both packages are published on [Packagist](https://packagist.org/packages/al-falaq/al-falaq) and released under the MIT License.

## Quick start

```bash
composer require al-falaq/al-falaq
```

```php
use AlFalaq\AlFalaq\Prayer\Enums\CalculationMethod;
use AlFalaq\AlFalaq\Prayer\Enums\Prayer;
use AlFalaq\AlFalaq\Prayer\Services\PrayerTimesCalculator;
use AlFalaq\AlFalaq\SharedKernel\ValueObjects\CivilDate;
use AlFalaq\AlFalaq\SharedKernel\ValueObjects\Coordinates;

$schedule = PrayerTimesCalculator::default()->calculate(
    Coordinates::fromDegrees(3.1390, 101.6869), // Kuala Lumpur
    CivilDate::fromYmd(2025, 3, 1),
    CalculationMethod::MUSLIM_WORLD_LEAGUE->defaultParameters(),
);

echo $schedule->forZone(new DateTimeZone('Asia/Kuala_Lumpur'))
    ->timeFor(Prayer::FAJR)
    ->format('H:i');
```

## Principles

- **Offline and deterministic.** Same inputs, same outputs — always. Testable, replayable, and safe to cache.
- **No hidden state.** The library never reads the clock or the network; time is computed in UTC and converted for display at the edge.
- **Explainable results.** Opt-in metadata exposes source IDs, effective parameters, and warning codes so a stored time can be audited later.
- **Community conventions, made explicit.** Frozen calculation presets checkable against published timetables.
- **Framework-agnostic core.** Plain value objects and factories work in Laravel, Symfony, WordPress, or plain PHP.

## Documentation

- [Getting started](https://al-falaq.github.io/al-falaq/getting-started/)
- [Prayer times](https://al-falaq.github.io/al-falaq/prayer-times/) · [Qibla](https://al-falaq.github.io/al-falaq/qibla/) · [Hijri converter](https://al-falaq.github.io/al-falaq/hijri-converter/) · [Moon sighting](https://al-falaq.github.io/al-falaq/moon-sighting/)
- [Citations and provenance](https://al-falaq.github.io/al-falaq/citations/)

## Contributing

Contributions are welcome. See each repository's `CONTRIBUTING.md` for its rules, and run `composer ci` before opening a pull request. Please report suspected vulnerabilities privately through the repository's Security tab rather than in a public issue.

## License

All projects are released under the [MIT License](https://github.com/Al-Falaq/al-falaq/blob/main/LICENSE).
