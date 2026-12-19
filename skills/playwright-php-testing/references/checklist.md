# Before Handing a Test Over

Go through each line. A test that clears every one is worth keeping.

## The test reads like the scenario

- [ ] Instead of `testCheckout2()`, the method name states the behavior: `testExpiredCouponShowsAnError()`.
- [ ] The body follows the scenario: start page, user actions, final outcome.
- [ ] Setup that is not the behavior under test (session, data, stubs) lives in `setUp()` or a base class.

## Locators

- [ ] Each locator uses a role, a label or visible text, with `getByTestId()` only where nothing visible identifies the element.
- [ ] No XPath, no positional CSS (`:nth-child`), no styling classes.
- [ ] No `first()`, `last()` or `nth()` unless the position itself is what the test checks.

## Assertions

- [ ] Instead of `assertTrue($locator->isVisible())`, every check goes through `$this->expect()`.
- [ ] URLs in `toHaveURL()` are complete, built with the suite's `url()` helper, or a `Regex` on the full URL.
- [ ] `toHaveText()` gets the whole text of the element; a part of it goes through `toContainText()`.
- [ ] Beyond the absence of exceptions, the test asserts the outcome the user sees.

## Reliability

- [ ] No `sleep()`, `usleep()` or fixed wait anywhere.
- [ ] No timeout raised beyond the defaults without a comment saying which slow operation needs it.
- [ ] The test passes alone (`--filter`) and within the whole group.
- [ ] No test depends on another; data created by the test uses unique values.
- [ ] Third-party services are stubbed.

## Proof

- [ ] The test ran green headless, the way CI runs it.
- [ ] Changing one expected value made it fail with a readable message, then the change was reverted.
- [ ] The class is `final`, typed, uses `#[CoversClass]` and `#[Group('e2e')]`.
