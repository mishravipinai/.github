## EA-XXXX: Short description

<!-- PR title and every commit message must contain the ticket id (EA-1234). Branch: EA-1234 or h_prod_EA-1234. Max 10 files. -->

### What changed and why


### Reviewer checklist
CI already enforces the analyzer rules, secret scan, SQL syntax, branch name, ticket ids and PR size.
These items need a human:

**Code**
- [ ] Names of variables, methods and parameters are meaningful
- [ ] Complex logic (more than 5–10 lines) has explanatory comments; no spelling mistakes
- [ ] Each method does one job
- [ ] `internal` is used for types and members only needed inside this assembly
- [ ] No unused files or unnecessary project/package references left behind
- [ ] Errors flow to the common error-handling middleware; no ad-hoc if/else error handling

**Data access & performance**
- [ ] LINQ queries checked in SQL Profiler; only the needed columns are selected
- [ ] No repeated database hits for the same data within one request
- [ ] Performance checked with a realistic (large) data volume
- [ ] Lookups use `Dictionary`/`HashSet` instead of repeated list searches; no avoidable `Enum.ToString()` in hot paths
- [ ] JSON serialization of large POCOs uses explicit property names (`[JsonPropertyName]`)
- [ ] No unnecessary middleware in the HTTP pipeline; response payloads are not excessive

**CSN Common API** (only when the change touches these areas)
- [ ] Audit log goes through `AuditLogAPI` → `SaveAuditLog`
- [ ] Email goes through `EmailLogAPI` → `SendandSaveEmailLog`; on UAT the subject contains "Test"
- [ ] Errors go through `ErrorLogAPI` → `SaveErrorLog`
- [ ] Utilities come from `UtilitiesList`
- [ ] SharePoint uploads go through `UploadFiles` → `UploadDocuments`
- [ ] Scheduler log goes through `SchedulerLogAPI` → `SaveSchedulerLog`, with `Environment` = Production/UAT and `SessionId` = `yyyyMMdd_HHmmss`

**Change set**
- [ ] The PR is small and focused on one change
