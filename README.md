# BlackEngine-Stat

**English** | [中文](README-CN.md)

Engine stat runtime for BlackEngine: bounded stat definitions, base values clamped to definition bounds, flat and percent modifier layers with source tracking, one-shot/removal APIs, effective value clamping, events, JSON config.

Part of the `BlackEngine-*` engine library family. Depends on `wang-json` (`WangJson`) for JSON parsing and resource validation.

## Features

- Stat definitions with `Id`, `Name`, `DefaultValue`, `MinValue`, `MaxValue`; `AddDef` rejects empty ids, invalid bounds, defaults outside bounds, duplicates (`bad_stat_def`, `duplicate_stat`)
- Base values via `SetBase` (clamped to definition bounds) and `BaseValue`
- Modifiers via `AddModifier(stat, kind, value, source)` where `kind` is `flat` or `percent`; negative modifiers are supported
- `RemoveModifier(id)`, `RemoveBySource(source)`, `ClearStatModifiers(stat)`, `ModifierCount(stat)`
- `SummaryOf(stat)` returns `Summary { Base, Flat, Percent, Value }` where `Value = clamp((Base + Flat) * (100 + Percent) / 100, Min, Max)`; `Effective(stat)` returns the clamped value
- `DrainEvents` and `LoadConfig` (`stats[]` with optional initial `modifiers[]`); errors via `LastError` (`invalid_json`, `not_object`, `missing_stats`, `bad_stat_def`, `duplicate_stat`, `unknown_stat`, `bad_kind`, `unknown_modifier`)

## Directory Layout

```
BlackEngine-Stat/
├── wang.toml
├── LICENSE
├── README.md
├── README-CN.md
├── src/
│   ├── Lib.wang          # runtime API (entry)
│   ├── Resources.wang    # manifest/config validators (WangJson)
│   └── resources/        # default resources shipped with the library
│       ├── manifest.json
│       └── default-stats.json
└── tests/
    ├── Stat.test.wang
    ├── Resources.test.wang
    ├── Fixture.test.wang
    └── resources/        # test-only fixtures (never shipped as defaults)
        └── sample-stats.json
```

## API Overview

- `New`, `AddDef`, `FindDef`, `SetBase`, `BaseValue`
- `AddModifier`, `RemoveModifier`, `RemoveBySource`, `ClearStatModifiers`, `ModifierCount`
- `SummaryOf`, `Effective`, `DrainEvents`, `LoadConfig(box, json)`

## Resources and Testing

- Default resources: `src/resources/manifest.json`, `src/resources/default-stats.json`; test fixture `tests/resources/sample-stats.json`
- Tests: `Stat.test.wang` (3), `Resources.test.wang` (1), `Fixture.test.wang` (1)
- See the scoped Wang 1.0.11 verification below.
- Run from the library root:

```bash
wang test tests/Stat.test.wang
wang test --native tests/Stat.test.wang
```

## License

See `LICENSE`.

## Wang / BlackEngine compatibility

Requires Wang **1.0.11** and declares BlackEngine **>=0.5.0**. Use `wang-toolchain.toml`, `blackengine-module.toml` and the immutable v3 `wang.lock`. Install the exact `WangJson` commit `773cb30ac82968053c8108b3193bffce6f522b84`; do not refresh the lock implicitly.

Actual Mac ARM64 official Wang v1.0.11 (`CWANG=0`): strict ownership check clean; source VM, WBC, native each **5/5** across `Stat.test.wang`, `Fixture.test.wang`, `Resources.test.wang`. This is focused library verification, not future engine versions or other target qualification.
