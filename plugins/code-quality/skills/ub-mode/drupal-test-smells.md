# Drupal test smells

Check each new or changed PHP test against this list: in Build mode as you
write it, in Review mode for the tests a PR adds. Most of these tests pass
coverage, and some kill mutants, so the tools won't flag them for you. Each
entry says what the tools show.

## Asserting the container wiring

`$this->assertInstanceOf(InvoiceTotals::class, $this->container->get('my_module.invoice_totals'));`

This proves `services.yml` names the class. Any test that uses the service
already fails loudly if it doesn't. Replace it with a test of something the
service works out. Tools: it covers the constructor and kills no mutants.

## Returning the mock, then asserting it came back

A storage mock with `->willReturn($node)`, then
`$this->assertSame($node, $loader->load(5));`

The test checks its own fixture. Use a Kernel test with a saved entity, or
assert what the code does with the entity it loaded. Tools: mutants in the
code between the load and the return can survive, because the assertion only
sees the mock's value pass through.

## Working out the expected value with the code's own formula

`$this->assertSame(round($net * 1.15, 2), $calculator->gross($net));`

If the formula is wrong, both sides are wrong together. Write the expected
value as a literal worked out by hand, or taken from the spec:
`$this->assertSame(115.0, $calculator->gross(100.0));`. Tools: mutants in
`gross()` are killed, so mutation testing hides this one. Read the test.

## Testing Drupal core instead of your module

`$node->setTitle('A'); $this->assertSame('A', $node->getTitle());`

That is core's test. Delete it, or test the hook or subscriber of yours that
reacts to the change. Tools: your module's coverage doesn't move.

## Counting calls to internal methods

`$cache->expects($this->once())->method('buildCacheKey');`

This breaks on any refactor and passes when the result is wrong. Assert the
result. Count calls only where the call is the effect: sending mail, an HTTP
request, putting an item on a queue. Tools: mutants that change the result
can survive.

## Testing only the refusal

Anonymous gets access denied, and no test shows that an editor gets in. Code
that denies everyone passes. Test both sides of every access check. Tools: a
mutant that denies everyone can survive.

## Matching the exception message

`$this->expectExceptionMessage('Invalid invoice 7');`

This fails when someone rewords the message and says nothing about
behaviour. Assert the exception class. Check the message only when a user
sees it. Tools: none. It only fails on a wording change.

## Checking only the status code

A Functional test that calls `statusCodeEquals(200)` and nothing else. A page
that shows an error message with a 200 passes. Assert the text the user sees,
or the entity the form saved. Tools: Functional tests drive the site in
another process, so they add no coverage and mutation testing can't see them.

## Checking that the module installed

Asserting `moduleExists()`, or that a base field exists. `setUp()` would
already have failed. Delete it. Tools: nothing.

## Asserting what the language already enforces

`$this->assertInstanceOf(MarkupInterface::class, $formatter->describe($error));`
when `describe()` declares `: MarkupInterface` under `strict_types`.

A wrong type throws a `TypeError` before the assertion runs. Delete it. Keep
a type assertion only where the signature allows the wrong type: a union
type, `mixed`, or no return type. Tools: no mutant can make it fail.
