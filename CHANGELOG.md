# Changelog

## 0.2.0

This version is stricter: two kinds of input that were accepted before are now invalid.

- BH series numbers with the letter `I` or `O` in the series, such as `22 BH 1234 IO`, are now invalid. Rule 50(8) of the Central Motor Vehicles Rules, 1989 leaves out both letters (notification G.S.R. 594(E), 26 August 2021).
- Letters outside A to Z are no longer turned into other letters. `MH 12 ß 1234` was read as `MH 12 SS 1234`, and now it is invalid. `getStateName` follows the same rule.
- The README explains that `normalize` can give the same result for two numbers without series letters, such as `GJ 5 1234` and `GJ 51 234`.
- The homepage is now https://indian-vehicle-number.vijaymisal.tech.

## 0.1.5

- LICENSE names Vijay Misal as the copyright holder.
- CI tests Node 18, 20, 22 and 24 (was only 20).

## 0.1.4

- Set the npm `author` field to Vijay Misal (https://github.com/vjymisal0).

## 0.1.1

- Added top-level `main`, `module` and `types` fields for tools that ignore `exports`.
- Exposed `./package.json` in the exports map.

## 0.1.0

- Initial release: `parse`, `isValid`, `normalize`, `format`, `getStateName` and `STATES`.
- Supports standard registrations and Bharat (BH) series numbers.
