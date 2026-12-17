# Automated Testing Pipeline Report

**Student ID:** 201710376

## 1. Which defect did you find first, and which test exposed it? What was the fix?

The first defect I found was in `OrderService.checkout()`: the validation checked `if (quantity < 0)` instead of rejecting zero, which allowed orders with `quantity = 0` to succeed and charge the payment gateway. This was exposed immediately by the unit test `zeroQuantityIsRejected` (which expected an `IllegalArgumentException` and zero interactions with `PaymentGateway`).

- **Fix:** Changed the condition in `OrderService.java` from `if (quantity < 0)` to `if (quantity <= 0)`.

*(Note: I also found and fixed a second defect in `OrderService.applyDiscount()`, where `if (subtotal >= 100)` applied the 10% discount at exactly 100 instead of strictly greater than 100. That was exposed by `subtotalExactly100DoesNotReceiveDiscount` and fixed by changing `>= 100` to `> 100`.)*

## 2. Which of the three levels gave you feedback fastest? Which was slowest? Give the times you saw.

- **Fastest:** **Unit tests** (`unit-tests`) — took **[اكتب الوقت الفعلي هنا، مثلاً: 22s in CI / ~3s locally]**. They run directly in memory with JUnit 5 and Mockito without starting Spring Boot or launching a browser.
- **Middle:** **API tests** (`api-tests`) — took **[اكتب الوقت الفعلي هنا، مثلاً: 45s in CI / ~1s locally after backend startup]**. They require starting the Spring Boot server and sending real HTTP requests, but do not need a browser.
- **Slowest:** **UI tests** (`ui-tests`) — took **[اكتب الوقت الفعلي هنا، مثلاً: 1m 20s in CI / ~4s locally]**. They are the slowest because the pipeline has to install Chromium with its OS dependencies, start the backend, launch a real browser, render the HTML page, and interact with the DOM.

## 3. Why do the UI tests run last, and what would happen to the pipeline time if you reversed the order?

UI tests run last to follow the **fail-fast** principle (matching the test pyramid). Unit tests are cheap and fast, API tests verify the HTTP contract without a browser, and UI tests are the most expensive and slowest. Putting UI tests last ensures that if business logic or an API endpoint is broken, the pipeline fails early and skips the expensive browser setup and UI execution (as demonstrated during the deliberate API failure run where `ui-tests` never started).

If the order were reversed (`ui-tests` -> `api-tests` -> `unit-tests`), every broken commit caused by a simple logic or API bug would first spend the full Chromium installation, Spring Boot startup, and browser execution time before failing. This would significantly increase wasted pipeline time and delay feedback to the developer.

## 4. What did you have to change in the tests so they could run on the pipeline and not only on your machine?

To make the Playwright tests portable between my local Windows machine (running Spring Boot from Eclipse) and the clean Linux (`ubuntu-latest`) CI environment:

- I used relative paths (`'/api/orders'` and `'/'`) relying on `baseURL: 'http://localhost:8080'` in `playwright.config.ts` rather than machine-specific paths or URLs.
- I avoided fixed sleeps (`waitForTimeout`) and used condition-based assertions (`expect(...).toBeVisible()` and `toContainText()`) so slower CI runners would not fail due to timing differences.
- In `.github/workflows/ci.yml`, instead of relying on a manually started server, I started Spring Boot in the background (`nohup mvn spring-boot:run ... &`) and added a `curl` polling loop to wait until port `8080` responded before executing Playwright.
- I installed Chromium using `npx playwright install --with-deps chromium` so headless Chromium has all required Linux system libraries in GitHub Actions.

## 5. One test that was flaky or failed for a reason you did not expect. What caused it?

[عدّل هذه الفقرة لتصف مشكلة فعلية واجهتك أثناء التشغيل — مثالان حقيقيان لتختار الأقرب لما حدث معك:]

**Example A (if Playwright failed locally before the backend was ready):**
When I first ran the Playwright API tests locally, they failed with a connection error (`ECONNREFUSED` on `localhost:8080`) even though the test code itself was correct. The cause was that the Spring Boot backend was not running yet (or had not finished booting on port 8080) when Playwright started sending requests. Starting the application first locally—and adding a `curl` readiness check loop in `ci.yml`—resolved the issue completely.

**Example B (if a test failed due to response format or unexpected behavior):**
When testing invalid input (`empty customerId` / `quantity = 0`) in Playwright API tests, attempting to parse the 400 response with `response.json()` fails unexpectedly because `OrderController` returns a plain-text error string (`e.getMessage()`) rather than a JSON object. Switching to `await response.text()` matched the actual API behavior and fixed the failure.
