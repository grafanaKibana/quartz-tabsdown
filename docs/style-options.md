# Style options

Styles are injected inline and use Quartz theme variables in light and dark mode. Put appearance settings under `options.styles`:

```yaml
options:
  styles:
    personality: underline
    underlinePlacement: auto
    gap: 8
```

All keys are optional.

| Key                  | Accepted values                             | Default                |
| -------------------- | ------------------------------------------- | ---------------------- |
| `size`               | `compact`, `default`                        | `default`              |
| `personality`        | `default`, `underline`, `separator`, `rail` | `rail`                 |
| `overflow`           | `scroll`, `wrap`                            | `scroll`               |
| `palette`            | `primary`, `secondary`                      | `primary`              |
| `accent`             | CSS color or `null`                         | `null` (Quartz accent) |
| `alignment`          | `start`, `center`, `equal-width`            | `equal-width`          |
| `themeButtonOutline` | boolean                                     | `false`                |
| `underlinePlacement` | `auto`, `top`, `right`, `bottom`, `left`    | `auto`                 |
| `underlineThickness` | `1`–`8` px                                  | `2`                    |
| `gap`                | `0`–`48` px                                 | `4`                    |
| `radiusMode`         | `auto`, `custom`                            | `auto`                 |
| `radius`             | `0`–`24` px                                 | `4`                    |
| `horizontalPadding`  | `0`–`48` px                                 | `36`                   |
| `contentSpacing`     | `0`–`48` px                                 | `12`                   |
| `sideWidth`          | `192`–`320` px, step `8`                    | `192`                  |
| `iconSize`           | `12`–`32` px                                | `16`                   |
| `iconSpacing`        | `0`–`16` px                                 | `6`                    |
| `selectedFontWeight` | `thinner`, `default`, `bolder`              | `default`              |
| `nestedStyle`        | `card`, `flat`                              | `flat`                 |
| `motion.speed`       | `0`–`500` ms, step `20`                     | `160`                  |
| `motion.disabled`    | boolean                                     | `false`                |

Legacy `theme-default`, `medium`, and `bold` selected weights are normalized to `default`, `default`, and `bolder`.

## Position overrides

Each `positions.top`, `positions.bottom`, `positions.left`, and `positions.right` object accepts:

| Key           | Accepted values                                       | Default                                          |
| ------------- | ----------------------------------------------------- | ------------------------------------------------ |
| `personality` | `inherit`, `button`, `underline`, `separator`, `rail` | `inherit` (top/bottom); `underline` (left/right) |
| `palette`     | `inherit`, `primary`, `secondary`                     | `inherit`                                        |
| `alignment`   | `inherit`, `start`, `center`, `equal-width`           | `inherit`                                        |

Position overrides apply only to authored fences in that position. The public `mountTabs` runtime uses global styles.
Partial position objects retain the default for every omitted key.

## Behavior notes

- A fence's `config: position=top|bottom|left|right, layout=one|multi` marker still controls its position and overflow.
- A scrolling tab list fades at whichever edge still hides tabs. `--tabsdown-edge-fade-size` sets the fade length (default `2.5rem`) on `.tabsdown__tablist`; `0px` turns the fade off.
- `motion.disabled: true` disables motion regardless of speed. `prefers-reduced-motion` also disables it.
- Separator uses 80%-length dividers between controls on the same row or column. Rail keeps 44 px touch targets on coarse pointers.
- `size: compact` matches Obsidian Tabsdown Compact: 28 px Rail tabs on a 0.25 rem track, and one-third of `horizontalPadding` on every tab. `default` keeps 36 px Rail tabs on a 0.375 rem track and the full padding.
- Primary accents selected Separator text and the selected Rail segment. Secondary stays neutral, including in nested blocks: its selected Rail segment fills with `--lightgray`, the same hairline gray Obsidian Tabsdown uses.
- Equal width with Wrap aligns complete rows and expands the final row.
- `radiusMode: auto` uses a theme-supplied `--radius-s`, falling back to `4px` when the theme does not supply it. `custom` uses `radius`. For compatibility, setting `radius` without `radiusMode` selects Custom, including `radius: 0`; an explicit mode always wins and the radius value remains available.
- Button uses the resolved radius on each tab row or column's outer corners and the theme baseline on inner corners. Rail uses the resolved radius on each tab and `radius + 0.375rem` on the track, so the corners stay concentric around its fixed padding. Underline and Separator remain square.
- Use Quartz `custom.scss` for one-off CSS. Supported variants should use `options.styles`.
