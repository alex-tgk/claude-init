# Test Coverage Report

Generate comprehensive test coverage analysis across all projects, identifying gaps and areas needing improvement.

## Task

Analyze test coverage across the codebase and generate actionable improvement plan:

1. **Scan Project Type**
   - Identify project type (Python/Node.js/TypeScript)
   - Locate test configuration files
   - Find test directories

2. **Run Coverage Analysis**

   **For Python (pytest):**
   ```bash
   uv run pytest --cov=src --cov-report=html --cov-report=term
   ```

   **For Node.js/TypeScript (Vitest):**
   ```bash
   npm run test:coverage
   # or
   pnpm test:coverage
   # or
   nx affected --target=test --coverage
   ```

   **For Jest:**
   ```bash
   npm test -- --coverage
   ```

3. **Generate Coverage Reports**
   - Terminal summary (overall %)
   - HTML report (detailed view)
   - JSON report (programmatic access)
   - Coverage by file/directory
   - Uncovered lines highlighted

4. **Analyze Coverage Data**

   **Metrics to Report:**
   - Overall coverage percentage
   - Statements coverage
   - Branches coverage
   - Functions coverage
   - Lines coverage

   **By Category:**
   - Well-tested (≥90%)
   - Adequately tested (80-89%)
   - Under-tested (60-79%)
   - Poorly tested (<60%)
   - Untested (0%)

5. **Identify Critical Gaps**
   - Core business logic files with <80%
   - Public API functions with <90%
   - Error handling paths not covered
   - Edge cases not tested
   - Integration points not tested

6. **Generate Improvement Plan**

   **For each under-tested file:**
   - Current coverage %
   - Target coverage %
   - Uncovered lines (specific line numbers)
   - Missing test scenarios
   - Suggested test cases
   - Priority (High/Medium/Low)

7. **Output Format**

   ```markdown
   # Test Coverage Report

   ## Overall Statistics
   - Total Coverage: X%
   - Statements: X%
   - Branches: X%
   - Functions: X%
   - Lines: X%

   ## Coverage by Category
   ### Well-Tested (≥90%)
   - file1.ts: 95%
   - file2.py: 92%

   ### Under-Tested (60-79%)
   - file3.ts: 72% - Missing: error handling, edge cases
   - file4.py: 68% - Missing: async paths, validators

   ### Untested (0%)
   - utils/legacy.ts - Requires refactor first

   ## Priority Improvements

   ### High Priority (Core Business Logic)
   1. **src/services/auth.ts** (68% → 85%)
      - Lines not covered: 45-52, 78-82
      - Missing scenarios:
        - Invalid token handling
        - Concurrent refresh requests
        - Expired session recovery
      - Suggested tests:
        ```typescript
        it('should handle invalid tokens')
        it('should prevent race conditions on refresh')
        it('should recover from expired sessions')
        ```

   ### Medium Priority (Supporting Functions)
   2. **src/utils/validation.ts** (75% → 85%)
      - Lines not covered: 12-15, 34-38
      - Missing scenarios:
        - Malformed input
        - Edge case boundaries
      - Suggested tests: ...

   ## Recommended Actions
   1. Add tests for auth.ts error paths (est. 2 hours)
   2. Cover validation edge cases (est. 1 hour)
   3. Integration tests for user-service (est. 4 hours)
   4. Refactor and test legacy utils (est. 6 hours)

   ## Coverage Trend
   - Last week: X%
   - This week: Y%
   - Target: 85%
   - Progress: +/- Z%
   ```

## Expected Deliverables

- [ ] Coverage reports generated (HTML + terminal)
- [ ] Overall coverage percentage
- [ ] Files categorized by coverage level
- [ ] Critical gaps identified with line numbers
- [ ] Improvement plan with priorities
- [ ] Suggested test cases for each gap
- [ ] Time estimates for improvements
- [ ] Coverage trend analysis

## Quality Standards

Target coverage thresholds:
- **Core business logic:** 90%+
- **Public APIs:** 85%+
- **Utilities:** 80%+
- **Overall project:** 80%+

## After Generation

1. Review HTML coverage report
2. Identify highest-priority gaps
3. Create tickets for coverage improvements
4. Set up coverage threshold enforcement
5. Configure CI to fail if coverage drops
6. Schedule coverage review cadence (weekly/sprint)

## Integration with CI/CD

Add coverage checks to CI:

```yaml
# .github/workflows/test.yml
- name: Run tests with coverage
  run: npm run test:coverage

- name: Enforce coverage threshold
  run: |
    if [ $(cat coverage/coverage-summary.json | jq '.total.lines.pct') -lt 80 ]; then
      echo "Coverage below 80%"
      exit 1
    fi

- name: Upload coverage report
  uses: codecov/codecov-action@v3
```
