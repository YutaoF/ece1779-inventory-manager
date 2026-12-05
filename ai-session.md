Add 2-4 meaningful interactions here.

Follow this for every interaction:

## Session 1 - Reviewing Backend API Design and Business Logic
 
### Prompt
 
You are a professional backend programmer. Can you review my current backend API design and identify any major
loopholes, missing business rules, or edge cases? Can you also help extend
the required business logic for the interaction between the frontend dashboard and reorder threshold
management (backend only)?
 
### AI Response (Summary)

The AI reviewed my design, saying they are basically covering all required logics (tons of words here omitted).
 
The AI recommended managing reorder thresholds independently for each
product-location pair, since different locations may have different
stock requirements. Under the suggested design, managers could update the reorder threshold
of an existing inventory record. If the corresponding product-location
record did not exist, the API would return a 404 error. The AI also
suggested restricting threshold management to managers and preventing
negative threshold values.
 
### What Our Team Did With It
The words recognizing my clean design of the backend APIs is useful ^^.
But the suggestions for stock operation "reorder threshold" was misleading:

- During user testing, we found that newly created
  products could not be assigned reorder thresholds until stock had been
  received. We considered this restriction inconsistent with how managers
  plan inventory in practice.

- We revised the business logic to allow managers to
  configure thresholds before the first delivery. Setting a threshold for
  a previously untracked product-location pair now creates an inventory
  record with a quantity of zero.

- We conducted PostgreSQL integration tests to verify
  threshold creation, existing stock preservation, manager permissions,
  and concurrent threshold updates and stock receipts.

## Session 2 - Identifying Potential Security Vulnerabilities

### Prompt

“Can you review our current system architecture and backend API design
for potential security loopholes? In particular, are there any risks
associated with the real-time update module?”

### AI Response (Summary)

The AI identified several potential security concerns, including cross-site WebSocket hijacking,
and continued access through expired or invalidated sessions.

It explained that a browser may automatically include session cookies
when establishing a WebSocket connection. Without appropriate origin
validation, an unrelated website could potentially establish a connection
using an existing authenticated session.

The AI recommended validating the Origin header during the WebSocket
handshake and verifying active login sessions. (It also provided security-related code that we reviewed and adapted for integration into our existing codebase.)

### What Our Team Did With It

- We reviewed the suggested security mechanisms
  against our architecture. We identified that the original
  Nginx configuration could remove the port number from the forwarded
  Host header, causing legitimate WebSocket connections to fail the
  same-origin comparison.

- We adjusted the Nginx configuration to preserve
  the original host and port. We also incorporated same-origin validation,
  session authentication, and active-account checks into WebSocket
  connection handling.

- We conducted integration tests to confirm that
  connections from unauthorized origins were rejected, disabled users
  could not establish connections, and logging out through one replica
  invalidated the corresponding live connection on another replica.
  We also verified that legitimate cross-replica inventory notifications
  continued to work.
