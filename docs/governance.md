# Palomar governance

Palomar launches with three named groups. Membership in one group does not
silently confer the powers of another, even when the initial memberships
overlap.

## Technical Maintainers

Technical Maintainers may maintain every Palomar repository, change the
software and its deployed behaviour, administer services and credentials, and
execute an approved moderation action through the validated private-database
workflow.

The initial Technical Maintainers are:

- Terence Tao
- Matthew Ballard
- Nestor Guillen
- Jaume de Dios

Additional Technical Maintainers:

- Aayush Rajasekaran

This is deliberately a high-trust operational role. It is intended for people
who can direct or review an urgent technical repair when another maintainer is
unavailable.

## Moderators

Moderators may authorize the retraction of one exact registered version from
the active public registry. A retraction preserves the canonical private
record and publishes only the minimal tombstone specified by the registry
contract. The authorizing moderator and the private reason are recorded in the
private Database; a Technical Maintainer executes the resulting validated
change. Restoration uses the same separation of authorization and execution.

The initial Moderators are:

- Jeremy Avigad
- Matthew Ballard
- Jaume de Dios
- Nestor Guillen
- Bryna Kra
- Kim Morrison
- Terence Tao
- Ravi Vakil
- Akshay Venkatesh

Moderation is exceptional public-data suppression, not an ordinary submitter
withdrawal and not deletion or rewriting of registry history.

A data-protection or copyright request, from a submitter or from anyone else,
arrives through the process in [lawful requests](lawful-requests.md) and is
decided by a Moderator under this section. The immutability and preservation
promises Palomar makes elsewhere hold against ordinary mutation and do not
displace applicable law: where a law that applies requires more than
suppression of the public projection, a Moderator may authorize the narrow
exception that document describes, on the same recorded terms as any other
moderation decision.

## Scientific Advisory Board

The Scientific Advisory Board advises on Palomar's scientific direction,
standards, and policy. Board membership carries no operational duty and, by
itself, no repository or moderation authority. The board does not review,
approve, or endorse individual submissions.

The initial Scientific Advisory Board is:

- Jeremy Avigad
- Matthew Ballard
- Jaume de Dios
- Nestor Guillen
- Bryna Kra
- Kim Morrison
- Terence Tao
- Ravi Vakil
- Akshay Venkatesh

## Confidential material

Technical Maintainers can read [confidential submissions](specification.md#confidential-submissions),
as they can every submission: through private submission state, the private
runs repository `PalomarConfidentialRuns`, and the Cloudflare and Namespace
accounts. Palomar discloses this to authors and participating journals rather
than restricting that access. Anyone with such access must:

- keep confidential submissions confidential, and read them only to operate
  Palomar;
- recuse from any confidential submission in which they have a conflict of
  interest, for example as an author, a competitor, or a referee or editor of
  the article it accompanies.

Moderators and Scientific Advisory Board members have no access to confidential
material by virtue of those roles.

## GitHub trust model

Palomar uses the GitHub Free plan. It does not plan to buy GitHub Team.
Organization teams are still used as named access groups; that feature is
distinct from the paid plan.

The `technical-maintainers` organization team has Maintain access to every
Palomar repository. The `moderators` team has only the private Database access
needed for the moderation workflow. The `scientific-advisory-board` team has no
repository permission merely by virtue of board membership. Base organization
permission is None, so access comes only from an explicit team or repository
grant.

Required checks and branch protection are used on public repositories. GitHub
Free does not provide the same protected-branch enforcement for the private
Database and Submission State repositories. Palomar explicitly accepts that
limitation rather than purchasing GitHub Team: those repositories retain
fail-closed validation, pinned automation, pull-request review where another
maintainer is available, and manual maintainer discipline. This is an accepted
trust boundary, not a claim that the private repositories are structurally
protected.

The initial overlap between groups is intentional. Future membership changes
should be made explicitly for each role and reflected here and on the public
website.
