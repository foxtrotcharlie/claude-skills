# PHP and Drupal commands for ub-mode

PHPUnit and Infection run inside DDEV (`ddev exec`). jscpd and the ub tools
run on the host. All output goes under `.metrics/`, which must already be in
`.git/info/exclude`.

- With Mutagen (DDEV's default on macOS), the container can run a file you
  just edited before the edit arrives. Run `ddev mutagen sync` before each
  test run after an edit. A test that "doesn't exist" is usually this.
- `ddev exec` reads stdin, so inside a `while read` loop it swallows the rest
  of the list. Give it `< /dev/null`.
- Infection only mutates class methods: it skips plain functions, so hooks in
  `.install` and `.module` files can't be mutated whatever their extension.
  Review them by hand (SKILL.md, Review step 4), and in Build mode say that
  their new tests could not be mutation-checked.
- PHPUnit can still score those functions. `--coverage-filter` takes only
  `.php`, so copy `phpunit.xml` to `.metrics/phpunit.xml` (prefix its `./`
  paths with `../`, drop `<logging>`) and list the files in `<source>`:
  `<include><file>../web/modules/custom/<module>/<module>.install</file>`.
  Each `<function>` in the XML report (`--coverage-xml`) has `crap` and
  `coverage`. Crap4J leaves functions out.

Find the PHPUnit config the repo uses in `.ddev/commands/web/phpunit`
(often `./phpunit.xml`). Check flags with
`ddev exec ./vendor/bin/phpunit --help`; the commands below are PHPUnit 11.

## Xdebug

Coverage needs Xdebug. Run `ddev xdebug status` first. If it's off, run
`ddev xdebug on` before measuring and `ddev xdebug off` afterwards. If it was
already on, leave it on.

Kernel tests run in separate processes, so loading Xdebug with `-d` options
on the parent PHP gives no coverage in the child processes. Use
`ddev xdebug on`. With it on, Xdebug's step-debug mode stopped Infection's
initial test run with exit 143. Prefix the command with
`XDEBUG_MODE=coverage`, as the commands below do.

## CRAP: one PHPUnit run

```sh
ddev exec XDEBUG_MODE=coverage ./vendor/bin/phpunit -c ./phpunit.xml \
  --coverage-filter web/modules/custom/<module>/src \
  --coverage-crap4j .metrics/crap4j.xml \
  --coverage-xml .metrics/coverage/coverage-xml \
  --coverage-clover .metrics/clover.xml \
  --log-junit .metrics/coverage/junit.xml \
  web/modules/custom/<module>/tests/src/Unit \
  web/modules/custom/<module>/tests/src/Kernel
```

- Pass only test directories that exist; PHPUnit stops on a missing path.
  Paths on the command line replace the config's test suites.
- Functional and FunctionalJavascript tests drive the site in another
  process, so their coverage doesn't count. Leave them out.
- Each `<method>` in `crap4j.xml` has `className`, `methodName`, `crap`,
  `complexity` and `coverage`. Report the methods in changed files.
- Crap4J scores class methods only, and `--coverage-filter` takes only `.php`
  files. Hooks in `.module`, `.install` and `.theme` files are not measured;
  say so.
- `--coverage-filter` takes a directory (`--coverage-filter <dir>` in
  PHPUnit 11). Given a single file, PHPUnit warned "Configured filter does
  not match any files" and wrote no coverage. Pass the module's `src`
  directory.
- `#[CoversClass]` and `#[CoversMethod]` limit a test's coverage to its
  targets. Methods those targets call show 0%, and Infection reports their
  mutants as "not covered". Check the test's coverage attributes before
  reporting a 0%.
- A PR spanning several modules: repeat `--coverage-filter` once per changed
  `src/` directory, and pass each module's test directories.
- A method no test reaches scores CC² + CC. That is the real score.
- If the module has no tests, say "no tests" once instead of listing every
  method.
- `coverage-xml` and `junit.xml` are for Infection, so it skips its own full
  test run.
- **Uncovered lines:** the XML report lists only lines that ran, so it can't
  show an uncovered line. Add `--coverage-clover .metrics/clover.xml`; its
  `<line type="stmt" count="0">` entries are the executable lines no test
  reached. Intersect those with the diff.
- Before running, count the tests (`--list-tests` with the same paths). If the
  run would take more than about ten minutes, offer the user a narrower one
  (the changed class's own test) and let them choose.

## Mutation: Infection

Use the pinned PHAR at `~/www/personal/tools/infection/infection.phar`. If
it's missing, ask the user to download a release there and record its version
in the tools README. Never add Infection to a team repo's `composer.json`.
Copy it in so the container can see it:

```sh
cp ~/www/personal/tools/infection/infection.phar .metrics/
```

`.metrics/infection.json5`. Paths are relative to this file:

```json5
{
  "source": { "directories": ["../web/modules/custom/<module>/src"] },
  "phpUnit": { "configDir": ".." },
  "tmpDir": "infection-tmp",
  "timeout": 100000,
  "logs": { "text": "infection.log" }
}
```

Infection estimates a mutant's run time by adding the whole test class's
time once per covering test method, and skips any mutant whose estimate
passes `timeout` (default 10 s). With Kernel tests that skips every mutant
("required more time than configured"). The high timeout stops that; check
progress every few minutes and stop a mutant that hangs.

**PHP enums crash Infection** without a bootstrap file. On a file that declares
an enum, 0.35.8 stopped at "Processing source code files: 0/1" with
`Expected an instance of PhpParser\Node\Stmt\Class_. Got:
PhpParser\Node\Stmt\Enum_`. Infection reflects each class it mutates, and
Drupal registers module namespaces only when the kernel boots, so a module's
enum isn't autoloadable. For a class that failure is skipped quietly; for an
enum it's fatal. Write `.metrics/infection-bootstrap.php`:

```php
<?php

// Register module namespaces, which Drupal only adds at kernel boot.
$loader = require __DIR__ . '/../vendor/autoload.php';
$root = __DIR__ . '/../web';
$it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($root . '/modules', FilesystemIterator::SKIP_DOTS));
foreach ($it as $file) {
  if (str_ends_with($file->getFilename(), '.info.yml') && is_dir($file->getPath() . '/src')) {
    $loader->addPsr4('Drupal\\' . substr($file->getFilename(), 0, -9) . '\\', $file->getPath() . '/src');
  }
}
```

and add `"bootstrap": "/var/www/html/.metrics/infection-bootstrap.php"` to
`infection.json5`. Use the absolute container path: a relative one failed to
resolve.

Mutate only the lines the branch changed, reusing the CRAP run's coverage:

```sh
ddev exec XDEBUG_MODE=off php .metrics/infection.phar \
  -c .metrics/infection.json5 \
  --coverage=coverage --skip-initial-tests --only-covering-test-cases \
  --with-uncovered \
  --git-diff-lines --git-diff-base=<remote>/<base> --threads=4 \
  --no-interaction --force-progress
```

- The base is the PR's base on the upstream remote, not a fork's `origin`.
  Check with `gh pr view --json baseRefName`.
- If the branch is behind its base, pass the merge-base hash
  (`git merge-base HEAD <remote>/<base>`) as `--git-diff-base`. Otherwise
  Infection counts the base's newer lines as changed.
- `--git-diff-lines` includes uncommitted changes, so Build mode can mutate
  before the first commit.
- Before calling an escaped mutant a gap, follow the changed value to the code
  that uses it. In one review an escape looked like a missing test from the
  method body alone. The method that saved the result made it equivalent.
- Mutants need no coverage driver, so `XDEBUG_MODE=off` keeps them fast.
- `--coverage` is relative to the config file's directory (`.metrics/`), like
  the paths inside it.
- Each mutant runs only the tests that cover its line.
- Pass `--with-uncovered`. Without it Infection generates no mutants on lines
  no test ran, so its "Mutation Code Coverage: 100%" means only that every
  mutant it made was covered, and an unrun line never shows up.
- Survivors are in `.metrics/infection.log`. Lines no test covers show as
  "not covered"; report them with the CRAP findings.
- If a flag is rejected, check `php .metrics/infection.phar run --help`.
- To check that new tests kill particular survivors, rerun them one at a time
  with `--id=<ID>` (the ID is in `infection.log`). `--filter` and positional
  paths can't be combined with `--git-diff-lines`. IDs stay valid while the
  source file is unchanged.

## Duplication: jscpd

```sh
npx --yes jscpd --format php --min-lines 4 --reporters console \
  web/modules/custom/<module>
```

jscpd matches exact token runs; it has no similarity score, and renamed
variables hide a copy from it. Its JSON report (`--reporters json --output
.metrics/jscpd`) names files by path relative to the scanned directory
(`src/Foo.php`). Report the clones that include a changed line.

## Timing

A PR with 6 source files across 3 modules: the coverage run of 259
Unit and Kernel tests took 18 minutes; Infection's 77 mutants took 37 minutes
on 4 threads. Tell the user before starting a run of that size.

A one-class bug fix: coverage from one Kernel
test file took about 3 minutes, Infection's 19 mutants about 2.5 minutes on 4
threads, and jscpd on the module about 1 minute.

A change to one enum, with three Kernel test files: PHPUnit reported about 6 seconds
for coverage, Infection's 74 mutants took under 2 minutes on 4 threads, and
jscpd about 4 seconds. A run is that fast when the tests build unsaved entities
and install no schema.

## Testing rendered markup

When a method returns `MarkupInterface` (a `t()` result or
`FormattableMarkup`), Twig prints it unchanged, so `(string) $markup` is
exactly what the page shows.

- Assert the cast string exactly, with an input that needs escaping, such as
  `O'Brien & <b>Co</b>`, on every route the method has: `@` and `%`
  placeholders, and any value built with `Link::toString()`. A missed or
  doubled escape then fails the text assertion.
- Add one real render to check that assumption still holds:
  `\Drupal::service('twig')->createTemplate('{{ value }}')->render(['value' => $markup])`.
- Don't assert `instanceof MarkupInterface` when the method declares
  `: MarkupInterface` under `strict_types`. A string return throws a
  `TypeError` first.

## Lint

Check that phpcs actually read each file: `phpcs -v <file>` prints
"0 files in queue" for an excluded one. An exclude pattern such as
`*/drush/Commands/*` also excludes `src/Drush/Commands/`, because
phpcs matches it without regard to case. Report excluded files as not linted.

## Drupal JavaScript

- Behaviors under `web/modules/custom/*/js` usually have no tests. crapper
  then scores them at 0% coverage; report "no JS tests" once, and mutation as
  not measured.
- A Vitest app in a subdirectory works with crapper and mutator:
  `crapper --root <app-dir> <files>`.
  If Vitest fails on the host because `node_modules` was built in the Linux
  container, report "not measured" and say why.
