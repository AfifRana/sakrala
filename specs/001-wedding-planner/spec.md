# Feature Specification: Wedding Planner Workspace

**Feature Branch**: `001-wedding-planner`

**Created**: 2026-08-12

**Status**: Draft

**Input**: User description: "Create a wedding planner application based on doc/diskusi-sakrala"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Coordinate the Wedding Timeline (Priority: P1)

As a couple planning a wedding, we can create a customizable timeline from months before the
wedding through the event day, assign each activity to a responsible person, and track priority and
completion so that important work is visible and does not get missed.

**Why this priority**: The timeline is the central coordination workflow and provides useful value
even before the other planning areas are populated.

**Independent Test**: Create a wedding workspace, add milestones for H-12 months and H-6 months,
assign activities, update their priorities and statuses, and confirm the resulting timeline accurately
shows overdue, upcoming, and completed work.

**Acceptance Scenarios**:

1. **Given** a couple has created a wedding workspace, **When** an owner adds a dated activity with
   an assignee, priority, and description, **Then** the activity appears in the correct chronological
   position with status "not started".
2. **Given** an existing activity, **When** its assignee marks it complete, **Then** all workspace
   participants see its completed status and completion date.
3. **Given** an activity deadline has passed without completion, **When** a participant opens the
   timeline, **Then** the activity is clearly identified as overdue without losing its original date.

---

### User Story 2 - Compare Venues, Vendors, and Budget (Priority: P2)

As a couple, we can record venue surveys, vendor choices, and budget items in one workspace so that
we can compare alternatives, choose whether to use a vendor or prepare an item ourselves, and monitor
estimated and actual spending.

**Why this priority**: Venue, vendor, and budget decisions are financially significant and depend on
shared, comparable information.

**Independent Test**: Record two venues, two vendors, and multiple budget items; compare their costs
and availability; select preferred options; and confirm budget totals and remaining funds update.

**Acceptance Scenarios**:

1. **Given** a venue survey is being recorded, **When** the user enters its address, estimated cost,
   available dates, and booking requirements, **Then** the venue can be compared with other candidates.
2. **Given** vendor candidates exist for a category, **When** the couple selects one candidate,
   **Then** the selected vendor and its contact information are visible from the related budget item.
3. **Given** estimated and actual costs have been entered, **When** the budget is viewed, **Then** it
   shows totals, variance, and remaining funds without counting an item more than once.

---

### User Story 3 - Manage Guests and Important Contacts (Priority: P3)

As a couple, we can maintain guests and important contacts, including relationships, contact details,
accommodation needs, and planned gifts, so that invitations and hospitality can be coordinated.

**Why this priority**: Guest information is essential to capacity, accommodation, gifts, and event-day
coordination, but can be delivered independently of purchasing decisions.

**Independent Test**: Add guests and non-guest contacts, record accommodation and gift details for
selected guests, search and filter the lists, and confirm summary counts remain accurate.

**Acceptance Scenarios**:

1. **Given** a new guest, **When** the user records the guest's name, contact, relationship, and
   attendance status, **Then** the guest appears in the guest list and relevant counts.
2. **Given** a guest needs accommodation, **When** accommodation requirements are added, **Then** the
   details remain associated with that guest and can be included in an accommodation summary.
3. **Given** an important contact such as a vendor, KUA officer, RT, or RW representative, **When** the
   contact is recorded, **Then** participants can find it by name, role, or category.

---

### User Story 4 - Run the Wedding Events (Priority: P4)

As a couple and our event team, we can define the order of events for engagement, ceremony, and
reception, assign responsible people and officers, and record clothing requirements so that everyone
knows what happens, when, and who is involved.

**Why this priority**: This turns the broader plan into an operational event-day schedule after the
core preparation information exists.

**Independent Test**: Create an event-day rundown with ordered segments, assigned personnel, and
clothing details, then confirm participants can view a complete chronological briefing.

**Acceptance Scenarios**:

1. **Given** a wedding event, **When** segments are added with times and responsible people, **Then**
   the rundown displays them in chronological order.
2. **Given** a segment has assigned officers and clothing requirements, **When** a participant opens
   its details, **Then** all assignments and clothing information are visible together.
3. **Given** two segments are scheduled at conflicting times for the same person, **When** the conflict
   is created, **Then** the user is warned and can still resolve the schedule deliberately.

---

### User Story 5 - Prepare Documents, Packing, and Honeymoon Travel (Priority: P5)

As a couple, we can track required administrative documents, packing lists for each wedding stage,
and a dated honeymoon itinerary so that legal, logistical, and travel preparations are complete.

**Why this priority**: These are important supporting workflows that share deadlines and assignees but
can be added after the central timeline and event coordination are usable.

**Independent Test**: Create a KUA document checklist, packing lists for multiple event stages, and a
multi-day honeymoon itinerary; assign owners and deadlines; and verify completion and cost summaries.

**Acceptance Scenarios**:

1. **Given** an administrative requirement, **When** a document is added with an owner, deadline, and
   status, **Then** it appears in the administrative checklist and overdue summary.
2. **Given** packing items for engagement, gifts, ceremony, reception, and honeymoon, **When** items
   are filtered by stage, **Then** only items for the selected stage and their readiness are shown.
3. **Given** a honeymoon itinerary, **When** dated destinations, transportation, assignees, and notes
   are added, **Then** the itinerary is displayed in chronological order with no loss of detail.

### Edge Cases

- Two participants edit the same record before either sees the other's change; the later participant
  must be warned and offered the latest saved information before overwriting it.
- An assignee or contact is removed while still referenced by tasks, events, or travel plans; historical
  assignments must remain readable and require reassignment before the person can be fully removed.
- Wedding dates or event dates change after relative milestones have been created; users must be able
  to choose whether relative milestones move with the date or retain their calendar dates.
- Estimated price, quantity, or actual price is missing; totals must distinguish unknown amounts from
  zero-cost items.
- Duplicate guests, contacts, vendors, or packing items are entered; the user must be warned without
  blocking legitimate people or items with similar names.
- A date range, deadline, or event segment is invalid; the record must remain unsaved and explain the
  correction needed without discarding other entered values.
- A workspace contains no records in a planning area; that area must show an empty state with a clear
  action appropriate to the participant's permissions.
- A participant loses access while viewing the workspace; further changes must be blocked and the
  participant must be informed that permission has changed.

### User Experience and Accessibility *(mandatory for user-facing features)*

- **Established patterns**: Use consistent workspace navigation and shared terminology for assignee,
  deadline, status, priority, estimated cost, actual cost, and notes. Reuse the same create, edit,
  archive, filter, search, confirmation, validation, and status-feedback patterns across planning areas.
- **Required states**: Every list and detail workflow must define loading, empty, validation-error,
  save-error, conflict, success, archived, and permission-denied states where applicable.
- **Accessibility**: All workflows must support keyboard-only use, visible focus, meaningful labels,
  non-color status indicators, and WCAG 2.2 AA contrast. Primary workflows must remain usable on
  supported mobile and desktop viewports without hiding required actions or data.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow a couple to create a wedding workspace with wedding name, primary
  wedding date, optional related event dates, location summary, and preferred currency.
- **FR-002**: Workspace owners MUST be able to invite and remove collaborators and control whether each
  collaborator can manage records or only view them.
- **FR-003**: The system MUST keep an activity history identifying who created, changed, completed,
  archived, or restored each shared record and when the action occurred.
- **FR-004**: Users MUST be able to create, edit, archive, restore, search, sort, and filter records in
  every planning area available to their role.
- **FR-005**: The system MUST provide a unified summary of upcoming deadlines, overdue work, unresolved
  scheduling conflicts, budget status, and incomplete high-priority items.
- **FR-006**: Users MUST be able to create timeline milestones relative to the primary wedding date or
  on fixed calendar dates and customize their labels and ordering.
- **FR-007**: Timeline activities MUST support date or deadline, assignee, status, priority, description,
  related planning area, and completion date.
- **FR-008**: Activity status MUST distinguish at least not started, in progress, blocked, and completed.
- **FR-009**: Users MUST be able to record honeymoon itinerary entries with date and time, destination,
  responsible person, transportation method, description, and optional estimated or actual cost.
- **FR-010**: Users MUST be able to maintain packing lists separately for engagement, gift presentation,
  ceremony, reception, and honeymoon stages.
- **FR-011**: Packing items MUST support item name, stage, assignee, readiness status, expected price,
  actual price, quantity, availability deadline, and notes.
- **FR-012**: Users MUST be able to maintain administrative document requirements with document name,
  purpose, issuing or receiving organization, assignee, deadline, status, and notes.
- **FR-013**: Users MUST be able to record venue candidates with name, address, contact information,
  capacity, estimated cost, available dates, booking requirements, status, and notes.
- **FR-014**: Users MUST be able to compare venue candidates using cost, capacity, availability, and
  booking status, and mark a preferred or selected venue.
- **FR-015**: Users MUST be able to maintain vendor candidates by category, including name, contact
  information, offered services, estimated and quoted costs, availability, status, and notes.
- **FR-016**: Users MUST be able to mark a preferred or selected vendor in each category while retaining
  unselected candidates for comparison.
- **FR-017**: Users MUST be able to maintain budget items with category, description, source option
  (vendor or self-prepared), related vendor, quantity, estimated unit cost, actual unit cost, payment
  status, due date, and notes.
- **FR-018**: The budget MUST calculate estimated totals, actual totals, paid amounts, unpaid amounts,
  variance, and remaining funds using the workspace currency.
- **FR-019**: Unknown costs MUST be excluded from numeric totals and shown separately from zero-cost items.
- **FR-020**: Users MUST be able to maintain guests with name, contact information, relationship to the
  couple, household or group, invitation status, attendance status, number attending, and notes.
- **FR-021**: Guest records MUST support optional accommodation requirements, accommodation status,
  arrival and departure details, and optional gift details.
- **FR-022**: The guest area MUST provide totals by invitation status, attendance status, relationship,
  accommodation need, and number attending.
- **FR-023**: Users MUST be able to create wedding events and ordered event segments with date, start
  and end times, location, description, responsible person, and status.
- **FR-024**: Event segments MUST support assigned officers or participants, their roles, contact
  references, and clothing requirements.
- **FR-025**: The system MUST warn users about overlapping event assignments for the same person and
  allow an authorized user to acknowledge or resolve the conflict.
- **FR-026**: Users MUST be able to maintain important contacts with name, contact methods, role,
  category, organization, related vendor or event, and notes.
- **FR-027**: A person or organization used in multiple planning areas MUST be linkable to one contact
  record without forcing unrelated records with similar names to merge.
- **FR-028**: The system MUST preserve historical references when a related contact, vendor, guest, or
  collaborator is archived.
- **FR-029**: The system MUST warn users before saving a likely duplicate guest, contact, vendor, venue,
  activity, or packing item and allow an authorized user to confirm it is distinct.
- **FR-030**: The system MUST detect concurrent updates to the same record and prevent silent overwrites.
- **FR-031**: Workspace owners MUST be able to export the current timeline, budget, guest list, event
  rundown, document checklist, packing lists, and itinerary in a readable format.
- **FR-032**: Only workspace owners and invited collaborators MUST be able to access workspace data,
  subject to their assigned view or manage permission.

### Key Entities

- **Wedding Workspace**: The shared planning context, dates, location summary, currency, owners,
  collaborators, permissions, and aggregate status.
- **Timeline Milestone and Activity**: Relative or fixed planning points and assigned work, including
  deadlines, status, priority, descriptions, completion, and related records.
- **Honeymoon Itinerary Entry**: A dated destination or travel segment with transportation, assignee,
  cost, and notes.
- **Packing Item**: An item needed for a specific wedding stage, including ownership, readiness,
  quantity, cost, and availability deadline.
- **Administrative Requirement**: A required document or administrative action, its organization,
  owner, deadline, and completion status.
- **Venue Candidate**: A potential event location, including address, capacity, availability, costs,
  booking requirements, contacts, and selection status.
- **Vendor Candidate**: A service provider considered within a vendor category, including contacts,
  offering, availability, pricing, and selection status.
- **Budget Item**: A planned need linked optionally to a vendor or self-prepared option, with quantities,
  estimated and actual costs, payments, and deadlines.
- **Guest**: An invitee or household member with relationship, invitation and attendance status,
  accommodation needs, gift details, and attendance count.
- **Wedding Event and Segment**: A ceremony-related event and its ordered schedule segments, locations,
  assignments, participants, clothing requirements, and conflicts.
- **Contact**: A reusable person or organization record representing vendors, wedding party members,
  officials, community representatives, or other important contacts.
- **Activity History**: An immutable description of significant record changes, actor, and timestamp.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 90% of first-time users can create a workspace and add their first assigned
  timeline activity in under 5 minutes without assistance.
- **SC-002**: At least 95% of users can locate an overdue high-priority activity, identify its assignee,
  and update its status in under 45 seconds.
- **SC-003**: Budget totals match independently calculated expected values for 100% of acceptance-test
  datasets, including unknown prices, zero-cost items, quantities, partial payments, and actual costs.
- **SC-004**: Guest, accommodation, and attendance summaries match their underlying records for 100%
  of acceptance-test datasets containing up to 2,000 guests.
- **SC-005**: At least 90% of test participants can identify the next event segment, responsible person,
  assigned officers, and clothing requirements in under 30 seconds on mobile or desktop.
- **SC-006**: Primary list and detail views show usable content within 2.5 seconds for a workspace with
  5,000 planning records under the agreed reference device and network conditions.
- **SC-007**: Search, filtering, sorting, and status updates acknowledge user input within 100 milliseconds
  and present the completed result within 1 second for 95% of measured interactions under reference conditions.
- **SC-008**: All critical workflows can be completed using only a keyboard and pass WCAG 2.2 AA checks
  for labels, focus visibility, contrast, and non-color status communication.
- **SC-009**: In usability testing, at least 90% of users complete one primary workflow in each planning
  area on their first attempt without encountering inconsistent terminology or control behavior.
- **SC-010**: No unauthorized participant can view or change a wedding workspace in access-control
  acceptance testing, and revoked access blocks subsequent changes immediately.

## Assumptions

- The first release supports one couple-owned workspace with explicitly invited collaborators; public
  event pages, guest self-service portals, and anonymous access are outside this feature's scope.
- Owners can manage workspace membership and all records; collaborators receive either view or manage
  permission for the workspace as a whole. More granular per-area permissions are deferred.
- Prices use one currency per workspace. Currency conversion, tax calculation, and financial-account
  integration are outside this feature's scope.
- Notifications outside the application, vendor marketplaces, booking transactions, electronic
  invitations, payment processing, and travel reservations are outside this feature's scope.
- Uploaded document contents and file storage are outside this feature's scope; administration tracks
  document requirements and completion metadata only.
- Dates and times use the workspace's chosen locale and time zone; the implementation plan will define
  supported locale and time-zone behavior.
- Records are archived rather than permanently deleted when they are referenced elsewhere.
- Representative acceptance data includes up to 5,000 planning records, 2,000 guests, 200 contacts,
  100 vendor candidates, and 50 concurrent invited collaborators in one workspace.