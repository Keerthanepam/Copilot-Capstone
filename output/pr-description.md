# feat: Implement Employee Leave Management

## 1. Summary

This pull request implements the approved Employee Leave Management feature as a Spring Boot application.

The implementation provides authenticated leave-request submission and employee-scoped viewing. Submitted requests default to `PENDING`, while the only supported status values are `PENDING`, `APPROVED`, and `REJECTED`. Employee ownership is derived from the authenticated username, and no employee edit or cancel operation is implemented.

Authentication is limited to exactly two in-memory identities configured through environment variables. PostgreSQL configuration is also environment-based.

## 2. Changes Made

- Added leave-request submission and own-request listing flows.
- Added server-side validation for required dates and reason, past dates, end-before-start dates, and malformed date input.
- Added authentication-derived employee ownership and repository-scoped listing by authenticated username.
- Added Spring Security configuration for exactly two environment-configured employee identities.
- Added controlled validation and persistence-failure responses that do not expose sensitive exception content.
- Added login, logout, submission, listing, and status-display UI templates.
- Added PostgreSQL schema constraints and JPA entity rules for required values and immutable submitted fields.
- Added no registration, edit, cancel, approval, status-transition, leave-balance, notification, reporting, or administrative functionality.
- Added or updated documentation, including `CHANGELOG.md` and this PR description.

## 3. Test Evidence

### Verification Status

**VERIFIED_WITH_LIMITATIONS**

### Maven Evidence

| Command | Result | Evidence |
|---|---|---|
| `mvn test` | BUILD SUCCESS | 22 tests run: 0 failures, 0 errors, 0 skipped |
| `mvn compile` | BUILD SUCCESS | Main and resource compilation completed successfully |

Test split:

- `LeaveRequestControllerTest`: 8 tests, 0 failures, 0 errors, 0 skipped.
- `LeaveRequestServiceTest`: 14 tests, 0 failures, 0 errors, 0 skipped.
- Combined total: 22 tests, 0 failures, 0 errors, 0 skipped.

Surefire reports confirm the test result:

- `target/surefire-reports/com.example.leave.controller.LeaveRequestControllerTest.txt`
- `target/surefire-reports/com.example.leave.service.LeaveRequestServiceTest.txt`
- `target/surefire-reports/TEST-com.example.leave.controller.LeaveRequestControllerTest.xml`
- `target/surefire-reports/TEST-com.example.leave.service.LeaveRequestServiceTest.xml`

The tests cover valid submission, Pending initialization, missing and blank fields, past dates, end-before-start dates, malformed dates, authentication guards, Employee A/B repository and listing privacy, and generic persistence-failure handling.

## 4. Known Limitations

- Live PostgreSQL was not started or contacted; JPA/schema constraint behavior against PostgreSQL is not deployment-grade confirmed.
- A live running application, real login sessions, browser submission/viewing, and live two-employee end-to-end verification were not executed.
- Controller tests use mocked services and MockMvc security contexts.
- Service tests use mocked repositories.
- No database-backed `@DataJpaTest` or live HTTP integration test was included.
- No direct database immutability test or live HTTP 404/405 edit/cancel test was executed.
- No network-based dependency/CVE scan was executed.

## 5. Reviewer Checklist

- [ ] Requirements are satisfied.
- [ ] Architecture is followed.
- [ ] Business logic is correct.
- [ ] Submission derives ownership only from the authenticated employee identity.
- [ ] Employee A cannot view or distinguish Employee B's leave requests.
- [ ] Unauthenticated submission and listing are rejected.
- [ ] Required fields, date rules, and controlled validation behavior are correct.
- [ ] Only `PENDING`, `APPROVED`, and `REJECTED` status values are supported.
- [ ] Security controls are appropriate.
- [ ] Input validation is implemented.
- [ ] Error handling is appropriate.
- [ ] No employee edit or cancel route or operation exists.
- [ ] Unit tests are included.
- [ ] Integration tests are included where required.
- [ ] Negative scenarios are covered.
- [ ] Documentation is updated.
- [ ] No secrets are exposed.
- [ ] Known limitations are documented.
- [ ] Decide whether live PostgreSQL and live end-to-end verification are required before deployment approval.

## Pull Request Metadata

- **Source branch:** `feature/employee-leave-management-pr`
- **Target branch:** `master`
- **Target repository:** `Prasan19/GHCP_Capstone`

## Publication Status

**FAILED** — No existing open PR was found and all publication prerequisites were satisfied. Publication failed because the authenticated account lacks write access to `Prasan19/GHCP_Capstone` and GitHub cannot resolve the source repository as an upstream fork. No Pull Request URL or number was returned.
