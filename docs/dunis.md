# dunis

dunis is a linter that checks Java code for `equals` comparisons between unrelated types.

## Why
`order.getId().equals(otherId)` where one side is a Long and the other an Integer always returns false. The code compiles and fails silently. The check reports each comparison with both types.

## Install
```sh
sdk install dunis
```

## Usage
```sh
dunis src/main/java
dunis --classpath target/classes src/
```
```java
var report = Dunis.mismatchedEquals(Path.of("src/main/java"));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
dunis exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `dunis src/main/java` on a project that has the mistake:
```
OrderService.java:118  Long.equals(Integer) is always false
```

## Options
| Flag | What it does |
|---|---|
| `--classpath PATH` | compiled classes for type info |
| `--json` | output findings as JSON |
| `--objects` | also flag Objects.equals with mismatched types |

## In CI
dunis works well as one step among other linters, because it checks a single thing and says exactly where. A first run of dunis on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
dunis:
  stage: test
  script:
    - dunis src/main/java
```

## Configuration
Defaults can live in a `.dunis.toml` file at the repository root, which dunis reads before parsing flags.
```toml
classpath = "target/classes"
json = true
objects = true
```

## Limits
It needs compiled classes for full type info. Generic code is checked with erased types.
