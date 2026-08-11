# Security Specification - Mundial Distribuidora

## Data Invariants
1. A **SacRecord** must be linked to the user who created it via `createdBy` (linked to `request.auth.uid` or email).
2. **Users** can only read their own profiles unless they are **Admin**.
3. **Audit Logs** (Modifications) are append-only. No user can delete or update a log entry.
4. **Roles** cannot be changed by the user themselves. Only an Admin can modify `users/{userId}/role`.
5. **Colaboradores** and **Presenças** data can only be modified by users with the appropriate internal roles (Supervisor or Admin).

## The Dirty Dozen (Attack Scenarios)

| ID | Attack Type | Description | Expected Result |
|----|-------------|-------------|-----------------|
| P1 | Identity Spoofing | User A tries to create a `SacRecord` with `createdBy: "User B"`. | PERMISSION_DENIED |
| P2 | Privilege Escalation | A regular operator tries to update their own role from "Operador" to "Admin". | PERMISSION_DENIED |
| P3 | State Shortcutting | User tries to update `createdAt` of a record after it was created. | PERMISSION_DENIED |
| P4 | Shadow Field Injection| User adds `isVerified: true` to their user profile to bypass checks. | PERMISSION_DENIED |
| P5 | Log Deletion | User tries to delete a modification log to hide their actions. | PERMISSION_DENIED |
| P6 | PII Leak | An unauthenticated user tries to list all emails in `/users`. | PERMISSION_DENIED |
| P7 | Invalid ID Injection | User tries to use a 1MB string as a document ID. | PERMISSION_DENIED |
| P8 | Cross-Record Edit | User tries to update a SAC record created by someone else. | PERMISSION_DENIED |
| P9 | Orphan Record | User tries to create a Presence record for a non-existent matricula. | PERMISSION_DENIED |
| P10| Bulk Scraping | Authenticated user tries to `list` all SAC records without filters. | PERMISSION_DENIED (if rules enforce relational filters) |
| P11| Timestamp Fraud | User sends a manual string for `updatedAt` instead of `request.time`. | PERMISSION_DENIED |
| P12| Resource Exhaustion| User sends a 2MB note in a `SacRecord` observations field. | PERMISSION_DENIED |

## Test Runner (Logic Verification)
A full `firestore.rules.test.ts` will be implemented to ensure the rules catch these payloads.
