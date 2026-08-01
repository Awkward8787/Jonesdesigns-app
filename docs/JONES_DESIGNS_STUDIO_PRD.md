# Jones Designs Studio — Product Requirements Document and Cursor Build Prompt

**Project:** Native iOS field, design, learning, and commerce application  
**Brand:** Jones Designs  
**Website:** jonesdesigns.org  
**Working app name:** Jones Designs Studio  
**Primary platform:** Native iPhone app using SwiftUI  
**Backend:** Self-hosted Appwrite  
**Commerce:** Self-hosted Medusa v2  
**Digital purchases:** Apple StoreKit 2  
**Document status:** Build-ready planning specification  
**Version:** 1.0  
**Date:** August 1, 2026

---

## 1. Executive Summary

Jones Designs Studio must not be a repackaged version of the website. The website remains the public marketing, portfolio, booking, and search-discovery surface. The iOS app becomes the operational workspace used before, during, and after an accent-wall or interior-design project.

The app is designed for:

- DIY students learning accent-wall construction.
- Professional accent-wall designers.
- Interior designers who need wall-planning utilities.
- Installers and crew members working on active jobs.
- Clients reviewing concepts, estimates, schedules, and approvals.
- Jones Designs administrators, instructors, and moderators.

The core product loop is:

1. Create a client and project.
2. Measure or scan a room.
3. Select the wall and generate a design.
4. Calculate materials and produce a cut list.
5. Build an estimate or proposal.
6. Obtain client approval and deposit.
7. Complete the job using Jobsite Mode.
8. Record expenses, time, progress, and completion.
9. Turn the completed project into a portfolio or community post.
10. Recommend relevant lessons and products.

The app must look architectural, premium, restrained, and professional. It must not use a rap, music, nightlife, graffiti, or entertainment-app visual language.

---

## 2. Website Research Baseline

The current Jones Designs website emphasizes:

- Wooden accent and feature-wall design.
- Education for DIY users and aspiring entrepreneurs.
- An online beginner course.
- Design consultations.
- Installation and portfolio work.
- A product shop.
- Project inspiration and visual examples.

The current online course is presented as a 56-week, 31-step program with a completion certificate and a listed price of $250. The app must not invent a conflicting course catalog or price without an approved catalog migration.

### Catalog rule

Before production release, Jones Designs must approve one authoritative record for:

- Course names.
- Course descriptions.
- Price.
- Lesson count.
- Duration.
- Access period.
- Website entitlement rules.
- App Store product identifiers.
- Refund and cancellation language.

---

## 3. Product Positioning

### Product statement

> Jones Designs Studio is a professional accent-wall design and installation workspace that helps users measure rooms, plan layouts, calculate materials, prepare estimates, manage projects, learn construction methods, and purchase physical products needed for a job.

### Website versus app responsibilities

#### Website

- Public brand presentation.
- Search-engine discovery.
- Portfolio browsing.
- Public service descriptions.
- Consultation lead capture.
- Public shop.
- Course marketing.
- Legal and support pages.

#### iOS application

- Client and project management.
- Room measurement and scanning.
- Layout generation.
- Material and spacing calculations.
- Cut-list generation.
- Estimates and approvals.
- Jobsite workflow.
- Time and expense capture.
- Course consumption and progress.
- Project-based shopping.
- Push notifications.
- Native camera, LiDAR, offline, and sharing capabilities.

### Non-goals

The initial app is not:

- A full general-purpose CAD application.
- A full accounting platform.
- A contractor licensing or permit service.
- An architectural engineering tool.
- A replacement for verified field measurements.
- A social network as its primary function.
- A website inside a WebView.
- A marketplace for independent third-party contractors in Release 1.

---

## 4. Product Principles

1. **Job-first:** Projects, measurements, and field work are more important than promotional content.
2. **Native utility:** Camera, photo markup, offline storage, notifications, RoomPlan, sharing, and haptics must be used where they improve work.
3. **One source of truth per domain:** Appwrite owns application data; Medusa owns commerce; StoreKit owns iOS digital transactions.
4. **Role-specific:** Clients, students, professionals, crew, and administrators receive different navigation and permissions.
5. **Field-safe:** Important jobsite actions must remain usable with weak or unavailable internet.
6. **Measurable accuracy:** Calculations show formulas, assumptions, units, rounding, and waste percentage.
7. **Approval history:** Client decisions and project changes are timestamped and auditable.
8. **No embedded secrets:** Administrative credentials never ship in the iOS binary.
9. **Progressive complexity:** Release a reliable project and calculator product before advanced AR or AI.
10. **Accessibility:** Dynamic Type, VoiceOver labels, adequate contrast, and accessible touch targets are required.

---

## 5. Target Users and Roles

### 5.1 Guest

Can:

- Browse public portfolio content.
- View service descriptions.
- Browse physical shop products.
- Preview course information.
- Use a limited wall-area calculator.
- Request a consultation.
- Create an account.

Cannot:

- Save projects.
- Generate proposals.
- Access paid lessons.
- Publish community posts.
- View private client or project information.

### 5.2 DIY Student

Can:

- Access owned course content.
- Save personal projects.
- Use measurement and material calculators.
- Create simple layouts.
- Save inspiration.
- Submit course projects.
- Join moderated community discussions.
- Purchase physical products.

### 5.3 Professional Designer

Can:

- Manage clients and projects.
- Use all design and estimating tools included in the professional entitlement.
- Create proposals and change orders.
- Request approvals.
- Track time, expenses, and project profitability.
- Create branded exports.
- Invite clients and crew.
- Use project-based material carts.

### 5.4 Crew Member / Installer

Can:

- Access assigned projects only.
- View approved plans and cut lists.
- Complete assigned tasks and checklists.
- Record time and progress photos.
- Report issues.
- Draft a change request.

Cannot:

- See company-wide financials.
- Edit company pricing defaults.
- Approve their own change orders.
- Access projects to which they are not assigned.

### 5.5 Client

Can:

- Access only projects explicitly shared with them.
- Review concepts and approved design versions.
- Approve or request revisions.
- Review estimates and change orders.
- View project schedule and progress.
- Message the project team.
- Pay for real-world project services and physical goods.

Cannot:

- See internal notes, profit margins, crew costs, or other clients.

### 5.6 Moderator

Can:

- Review reported community content.
- Hide, restore, or remove content.
- Restrict or suspend community participation.
- Review moderation evidence and audit history.

Cannot:

- Access business financials unless separately assigned an administrative role.

### 5.7 Administrator / Owner

Can:

- Manage all application data.
- Configure roles, templates, calculators, and content.
- Manage course metadata and entitlement mappings.
- Manage Medusa product mappings.
- Review audit logs.
- Moderate community content.
- Configure feature flags.
- Access operational dashboards.

---

## 6. Navigation Architecture

### 6.1 Guest navigation

1. Home
2. Inspiration
3. Learn
4. Shop
5. Account

### 6.2 Student navigation

1. Dashboard
2. Projects
3. Tools
4. Learn
5. Account

### 6.3 Professional navigation

1. Dashboard
2. Projects
3. Tools
4. Shop
5. Account

Learning and community are available from Dashboard and Account.

### 6.4 Crew navigation

1. Today
2. Jobs
3. Capture
4. Messages
5. Account

### 6.5 Client navigation

1. My Project
2. Designs
3. Approvals
4. Messages
5. Account

---

## 7. Core Functional Modules

## 7.1 Dashboard

### Professional dashboard

Shows:

- Today’s appointments.
- Active jobs.
- Pending client approvals.
- Draft estimates.
- Unordered material lists.
- Outstanding balances.
- Crew issues.
- Recent projects.
- Course or training recommendation.
- Shop order status.

### Student dashboard

Shows:

- Continue learning.
- Current project.
- Saved calculator results.
- Instructor feedback.
- Upcoming live session.
- Saved inspiration.

### Acceptance criteria

- Dashboard content is role-aware.
- Private data is never requested for a role that cannot view it.
- Every card has a meaningful action.
- Empty states explain the next step.
- Cached dashboard data is labeled when offline.
- Pull-to-refresh does not create duplicate requests.
- Loading, empty, success, partial, and failure states are implemented.

---

## 7.2 Clients

### Features

- Add client.
- Edit client.
- Add multiple contact methods.
- Store project address separately from billing address.
- Add client notes.
- Add preferred contact method.
- Invite client to portal.
- View all projects for a client.
- Archive client without deleting project history.

### Acceptance criteria

- A professional can create a client with name and at least one contact method.
- Duplicate email and phone warnings are shown.
- Client portal invitation can be resent.
- Internal notes are never visible to client accounts.
- Deleting a client with project history requires an archive or merge decision.

---

## 7.3 Projects

### Project fields

- Project name.
- Client.
- Property address.
- Room type.
- Project type.
- Lead source.
- Status.
- Target budget.
- Consultation date.
- Proposed installation date.
- Assigned team.
- Internal notes.
- Client-visible summary.
- Cover image.
- Created, updated, and archived timestamps.

### Status workflow

`lead`
`consultation_scheduled`
`measuring`
`designing`
`awaiting_design_approval`
`estimating`
`awaiting_estimate_approval`
`deposit_pending`
`materials_pending`
`scheduled`
`in_progress`
`punch_list`
`completed`
`archived`
`cancelled`

### Acceptance criteria

- Status transitions are validated.
- A project can contain multiple rooms and multiple walls.
- Project changes are written to an audit log.
- A client only sees client-visible content.
- Archived projects are hidden by default but searchable.
- The app supports offline creation of a draft project and later synchronization.

---

## 7.4 Room Measurement

### Manual measurement

Inputs:

- Unit system.
- Wall width.
- Wall height.
- Baseboard height.
- Crown molding height.
- Door width and height.
- Window width and height.
- Fireplace or built-in dimensions.
- Outlet and switch positions.
- Measurement notes.

Outputs:

- Gross area.
- Opening area.
- Net usable area.
- Linear perimeter.
- Confidence status.
- Verification status.

### Room scan

Later release:

- RoomPlan capture on compatible hardware.
- Manual correction.
- Wall selection.
- Door and window recognition.
- Exported scan file.
- Preview image.
- Measurement verification checklist.

### Acceptance criteria

- Feet/inches and metric units are supported.
- Decimal and fractional inches are normalized.
- Impossible values are rejected.
- Every calculation displays its assumptions.
- The user can mark measurements as field-verified.
- A warning states that generated quantities must be verified before purchasing or cutting materials.
- A non-LiDAR fallback always exists.

---

## 7.5 Layout Builder

### Template categories

- Board and batten.
- Vertical slat.
- Horizontal slat.
- Geometric.
- Herringbone.
- Chevron.
- Diamond.
- Media wall.
- Fireplace wall.
- Hidden-door wall.
- Stairwell wall.
- Custom freeform.

### Inputs

- Wall selection.
- Border width.
- Board width.
- Board thickness.
- Desired spacing.
- Panel count.
- Orientation.
- Symmetry.
- Waste percentage.
- Opening exclusion zones.
- Finish.
- Paint color.
- Lighting option.

### Outputs

- Scaled preview.
- Dimensioned plan.
- Board count.
- Spacing result.
- Linear footage.
- Cut-list draft.
- Material calculation.
- Client preview.
- PDF or image export.

### Acceptance criteria

- The builder never changes a field-verified measurement silently.
- Every generated plan stores the input version and calculation version.
- A user can duplicate a design version before editing.
- Client approval attaches to a specific immutable version.
- A revised design creates a new version.
- The freeform option is not included in MVP unless it can be implemented reliably.

---

## 7.6 Spacing Calculator

### Formula modes

- Equal gaps with fixed board width.
- Equal panels with fixed number of boards.
- Centered layout.
- Border-aware layout.
- Vertical and horizontal layout.
- Fractional-inch rounding.

### Acceptance criteria

- Results show board count, gap size, start offset, and end offset.
- The exact formula is available through an information sheet.
- Users can choose preferred rounding precision.
- The system warns when rounding creates cumulative drift.
- Results can be saved to a wall and added to a cut list.

---

## 7.7 Material Calculator

### Material categories

- MDF or lumber.
- Prefabricated slat panels.
- Sheet goods.
- Primer.
- Paint.
- Adhesive.
- Nails or screws.
- Caulk.
- Wood filler.
- Sanding materials.
- LED channel.
- LED strip.
- Electrical accessories.
- Protective covering.
- Waste.

### Calculation outputs

- Required quantity.
- Purchase quantity.
- Unit.
- Waste amount.
- Unit cost.
- Extended cost.
- Product mapping when available.
- Add-to-project-cart action.

### Acceptance criteria

- Inventory and price are never duplicated as authoritative Appwrite values.
- Medusa product data is retrieved when a mapped product exists.
- Unmapped materials can remain estimate-only line items.
- Users can override calculation assumptions, with overrides logged.
- A saved result identifies its formula version.
- The user can regenerate after a measurement or design changes.

---

## 7.8 Cut List

### Features

- Numbered pieces.
- Material type.
- Width, thickness, and length.
- Angle.
- Quantity.
- Intended position.
- Label.
- Completion status.
- Waste optimization later.
- Printable and shareable output.

### Acceptance criteria

- Cut-list items link to the design version that generated them.
- Manual edits are visually identified.
- Regeneration never overwrites a manually edited list without confirmation.
- Jobsite Mode supports checking off each piece.
- Export includes units and rounding precision.

---

## 7.9 Estimate and Proposal Builder

### Price components

- Consultation.
- Design.
- Preparation.
- Demolition.
- Materials.
- Labor.
- Lighting.
- Electrical.
- Delivery.
- Travel.
- Cleanup.
- Optional upgrades.
- Discount.
- Tax.
- Deposit.
- Balance.

### Outputs

- Draft estimate.
- Client-facing proposal.
- Branded PDF.
- Approval request.
- Revision request.
- Deposit request.
- Final invoice reference.
- Change-order conversion.

### Acceptance criteria

- Internal cost and margin are separated from client-facing price.
- A proposal version becomes immutable once sent.
- Client approval records user, timestamp, version, and response.
- Revisions create a new version.
- Physical service payments use the configured Medusa/payment flow, not StoreKit.
- Digital course or feature purchases never appear as Medusa service line items.
- PDF generation occurs on the server.
- The user can preview before sending.

---

## 7.10 Client Approval

### Approval types

- Design.
- Paint color.
- Material.
- Estimate.
- Change order.
- Installation date.
- Completion walkthrough.

### Acceptance criteria

- Approvals are explicit, not inferred from a message.
- Approval language identifies the exact version.
- The client can approve or request changes.
- The action is timestamped.
- Approved versions cannot be edited.
- Administrators can void an approval only with a logged reason.
- Email or push notifications are sent when an approval is requested and completed.

---

## 7.11 Jobsite Mode

### Features

- Large controls.
- Today’s job.
- Directions.
- Client contact.
- Approved design.
- Cut list.
- Material list.
- Tool checklist.
- Safety checklist.
- Task sequence.
- Time clock.
- Progress capture.
- Issue report.
- Change request.
- Punch list.
- Completion sign-off.

### Acceptance criteria

- Core project information is available offline after the project is downloaded.
- User can capture photos and notes offline.
- Sync conflicts are surfaced rather than silently overwritten.
- Sensitive financial fields are hidden from crew users.
- A crew member cannot alter the approved design.
- Jobsite Mode can be entered with no more than two taps from the crew dashboard.

---

## 7.12 Photo Capture and Markup

### Features

- Before, progress, issue, and after categories.
- Camera capture.
- Photo library selection.
- Crop.
- Draw.
- Arrows.
- Text notes.
- Measurement labels.
- Outlet, stud, opening, and issue markers.
- Side-by-side before and after.
- Client-visible toggle.
- Social export later.

### Acceptance criteria

- Original media is retained separately from markup.
- Upload resumes after interrupted connectivity.
- Media permissions include precise purpose descriptions.
- Client-hidden media never appears in the client portal.
- Deleted media follows account, project, retention, and legal rules.

---

## 7.13 Time and Expense Tracking

### Features

- Start and stop timer.
- Manual time entry.
- Labor category.
- Crew member.
- Mileage.
- Receipt capture.
- Expense category.
- Vendor.
- Amount.
- Project association.
- Reimbursement status.

### Acceptance criteria

- Users cannot edit another user’s time unless authorized.
- Administrative edits are audited.
- Project profitability excludes client-hidden costs from client views.
- Receipt uploads are private.
- Currency is configured per organization.
- Reports distinguish estimated from actual cost.

---

## 7.14 Learn

### Features

- Course catalog.
- Purchased and assigned courses.
- Lesson player.
- Progress.
- Notes.
- Downloads where permitted.
- Quizzes.
- Project submission.
- Instructor feedback.
- Certificates.
- Contextual lesson recommendations.

### Acceptance criteria

- Appwrite stores course metadata, progress, and entitlement references.
- StoreKit is used for digital purchases initiated inside iOS.
- Existing verified website customers can receive an entitlement.
- Restore Purchases is available.
- Course access is checked server-side.
- Downloaded video respects entitlement and access rules.
- Course prices and content match the approved catalog.

---

## 7.15 Shop

### Physical product categories

- Material kits.
- Sample kits.
- Wall art.
- Tools or accessories.
- Branded apparel.
- Physical guides or printed books.
- Project-specific kits.

### Acceptance criteria

- Product, variant, price, inventory, promotion, cart, order, shipping, payment, and fulfillment records come from Medusa.
- The app uses the Medusa Store API or a secure server facade.
- Medusa Admin credentials never ship in the app.
- The cart can be attached to a project.
- A material calculation can add mapped products to a cart.
- The user confirms quantities before checkout.
- Physical checkout is separate from StoreKit.
- Order history can display linked project context without duplicating Medusa as the source of truth.

---

## 7.16 Community

Community is not an MVP launch blocker. It should be enabled only after moderation is complete.

### Features

- Project showcases.
- Questions.
- Installation tips.
- Business and pricing discussions.
- Material and tool reviews.
- Student submissions.
- Official announcements.

### Required safety controls

- Report post.
- Report comment.
- Block user.
- Mute user.
- Content filters.
- Moderator queue.
- Published support contact.
- Community guidelines.
- Suspension and appeal workflow.
- Audit history.

### Acceptance criteria

- The app does not launch public posting without all required moderation controls.
- A blocked user’s content and direct interaction are hidden according to policy.
- Reports include evidence and status.
- Moderators can respond within the documented service level.
- User-generated media has size and type restrictions.
- Account deletion processes associated posts and comments according to the published policy.
- Community/social graph relationships (blocking, muting, reply threading, visibility edges, and moderation state) remain intact across sync, migration, and account lifecycle operations.
- Any community-layer repair or backfill process must be idempotent, auditable, and must not silently drop graph edges.

---

## 8. Design System

### Visual direction

- Architectural.
- High-end.
- Minimal.
- Masculine-neutral rather than music-oriented.
- Black, charcoal, white, warm stone, champagne, and natural wood.
- Strong photography.
- Thin dividers.
- Generous spacing.
- Precise alignment.
- Subtle motion.
- No graffiti, waveform, turntable, neon-club, rap, or nightlife motifs.

### Suggested tokens

```text
BackgroundPrimary: #050505
BackgroundSecondary: #111111
Surface: #171717
SurfaceElevated: #1E1E1E
TextPrimary: #F7F7F4
TextSecondary: #B8B5AF
AccentWarm: #C8A989
Border: rgba(255,255,255,0.12)
Success: system green
Warning: system orange
Error: system red
```

Use semantic colors in implementation so accessibility and appearance changes can be handled centrally.

### Typography

- Use Apple system type unless a licensed brand font is approved.
- Large headlines can use a restrained display weight.
- Body copy must remain highly readable.
- Dynamic Type is required.

### Interaction

- Minimum comfortable touch targets.
- Haptics for save, approve, complete, and error where appropriate.
- Destructive actions require confirmation.
- Calculations update predictably, not with distracting animation.
- Jobsite Mode prioritizes visibility and one-handed use.

---

## 9. Technical Architecture

## 9.1 iOS architecture

Recommended:

- SwiftUI.
- Feature-based modular structure.
- MVVM or unidirectional state architecture.
- Swift Concurrency with `async/await`.
- Repository layer.
- Protocol-driven dependency injection.
- SwiftData or an equivalent local persistence layer for offline cache and queued mutations.
- URLSession for Medusa REST APIs.
- Appwrite Apple client SDK when compatible with the installed self-hosted version.
- StoreKit 2.
- Keychain for sensitive device tokens or session material.
- OSLog for structured local logging.
- XCTest and XCUITest.

### Suggested Xcode structure

```text
JonesDesignsStudio/
  App/
    JonesDesignsStudioApp.swift
    AppEnvironment.swift
    AppRouter.swift
    DependencyContainer.swift
  Core/
    DesignSystem/
    Networking/
    Persistence/
    Security/
    Logging/
    Validation/
    Utilities/
  Services/
    Appwrite/
    Medusa/
    StoreKit/
    Notifications/
    Media/
    PDF/
    Sync/
  Features/
    Authentication/
    Dashboard/
    Clients/
    Projects/
    Measurements/
    LayoutBuilder/
    Calculators/
    CutLists/
    Estimates/
    Approvals/
    Jobsite/
    TimeExpenses/
    Learning/
    Shop/
    Community/
    Account/
  Models/
  Resources/
  Tests/
  UITests/
```

### Rules

- No force unwraps in production paths.
- No hard-coded API endpoints outside configuration.
- No real credentials in source control.
- No Medusa Admin token in the iOS application.
- No Appwrite server API key in the iOS application.
- No direct database access.
- No WebView as the main app architecture.
- No duplicate model declared independently across multiple features.
- No silent network failures.
- No placeholder production purchase flows.

---

## 9.2 Backend ownership

### Appwrite owns

- Authentication.
- Profiles.
- Organizations and memberships.
- Clients.
- Projects.
- Rooms and walls.
- Measurements and scans.
- Design versions.
- Material calculation records.
- Cut lists.
- Estimates and approvals.
- Change orders.
- Tasks and checklists.
- Time and expenses.
- Project media.
- Messages.
- Learning progress.
- Entitlements.
- Community and moderation.
- Notifications.
- External commerce links.
- Audit logs.

### Medusa owns

- Physical product catalog.
- Variants.
- Prices.
- Regions and currencies.
- Sales channels.
- Inventory.
- Stock locations.
- Promotions.
- Carts.
- Physical payment sessions.
- Orders.
- Fulfillment.
- Shipping.
- Returns and refunds.
- Commerce customer record.

### StoreKit owns

- iOS digital course transactions.
- In-app premium tool unlocks.
- Professional digital subscriptions.
- Apple transaction and renewal state.

---

## 10. Appwrite Data Model

**Important:** Cursor must inspect the installed self-hosted Appwrite version. Use the matching database/table/collection terminology and SDK API. Do not blindly copy cloud documentation or assume a version.

## 10.1 Tables / collections

### `profiles`

Fields:

- `user_id` string, unique.
- `display_name` string.
- `email_normalized` string.
- `phone` string nullable.
- `avatar_file_id` string nullable.
- `primary_role` enum.
- `organization_id` string nullable.
- `onboarding_completed` boolean.
- `unit_system` enum.
- `timezone` string.
- `created_at` datetime.
- `updated_at` datetime.
- `deleted_at` datetime nullable.

Permissions:

- User read/update own.
- Organization admin read selected member fields.
- Server function full access.

### `organizations`

Fields:

- `name`.
- `owner_user_id`.
- `logo_file_id`.
- `currency`.
- `unit_system`.
- `default_waste_percent`.
- `default_labor_rate`.
- `default_markup_percent`.
- `tax_enabled`.
- `tax_rate`.
- `status`.
- timestamps.

Permissions:

- Organization members read.
- Owner/admin update.
- Server function full access.

### `organization_members`

Fields:

- `organization_id`.
- `user_id`.
- `role`.
- `status`.
- `invited_by`.
- `invited_at`.
- `accepted_at`.

Indexes:

- organization + user unique.
- organization + role.
- user + status.

### `clients`

Fields:

- `organization_id`.
- `owner_user_id`.
- `display_name`.
- `email`.
- `phone`.
- `preferred_contact`.
- `billing_address_json`.
- `internal_notes`.
- `portal_user_id` nullable.
- `status`.
- timestamps.

Permissions:

- Organization professionals/admins.
- Client account receives only explicitly shared client-safe projection through server rules.

### `projects`

Fields:

- `organization_id`.
- `client_id`.
- `name`.
- `status`.
- `project_type`.
- `room_type`.
- `site_address_json`.
- `target_budget`.
- `consultation_at`.
- `installation_start_at`.
- `installation_end_at`.
- `cover_file_id`.
- `internal_summary`.
- `client_summary`.
- `offline_revision`.
- timestamps.

Indexes:

- organization + status.
- client + updated.
- installation date.
- archived status.

### `project_members`

Fields:

- `project_id`.
- `user_id`.
- `project_role`.
- `can_view_financials`.
- `can_edit_design`.
- `can_manage_tasks`.
- timestamps.

### `rooms`

Fields:

- `project_id`.
- `name`.
- `room_type`.
- `notes`.
- `scan_id` nullable.
- timestamps.

### `walls`

Fields:

- `room_id`.
- `name`.
- `width_base_units`.
- `height_base_units`.
- `baseboard_height_base_units`.
- `crown_height_base_units`.
- `verification_status`.
- `verified_by`.
- `verified_at`.
- `notes`.
- timestamps.

Store dimensions internally in a normalized base unit and format for display.

### `openings`

Fields:

- `wall_id`.
- `type`.
- `x`.
- `y`.
- `width`.
- `height`.
- `notes`.
- timestamps.

### `room_scans`

Fields:

- `room_id`.
- `source`.
- `device_capability`.
- `raw_file_id`.
- `preview_file_id`.
- `status`.
- `captured_by`.
- `captured_at`.
- `metadata_json`.

### `design_templates`

Fields:

- `name`.
- `slug`.
- `category`.
- `description`.
- `preview_file_id`.
- `formula_key`.
- `formula_version`.
- `minimum_app_version`.
- `is_active`.
- `is_premium`.
- `sort_order`.
- `configuration_schema_json`.

Public read for active previews; server/admin write.

### `design_versions`

Fields:

- `project_id`.
- `room_id`.
- `wall_id`.
- `template_id`.
- `version_number`.
- `status`.
- `configuration_json`.
- `calculation_snapshot_json`.
- `preview_file_id`.
- `export_file_id`.
- `created_by`.
- `supersedes_id` nullable.
- `locked_at` nullable.
- timestamps.

### `material_calculations`

Fields:

- `design_version_id`.
- `formula_version`.
- `input_snapshot_json`.
- `result_snapshot_json`.
- `waste_percent`.
- `created_by`.
- timestamps.

### `material_product_mappings`

Fields:

- `material_key`.
- `medusa_product_id`.
- `medusa_variant_id`.
- `conversion_rule_json`.
- `is_active`.
- timestamps.

This table maps calculation concepts to Medusa variants. It does not own Medusa price or inventory.

### `cut_lists`

Fields:

- `design_version_id`.
- `version_number`.
- `status`.
- `formula_version`.
- `items_json` or normalized child records.
- `has_manual_edits`.
- `generated_at`.
- timestamps.

### `estimates`

Fields:

- `project_id`.
- `version_number`.
- `status`.
- `currency`.
- `internal_cost_total`.
- `client_subtotal`.
- `discount_total`.
- `tax_total`.
- `client_total`.
- `deposit_amount`.
- `balance_amount`.
- `pdf_file_id`.
- `sent_at`.
- `locked_at`.
- timestamps.

### `estimate_items`

Fields:

- `estimate_id`.
- `category`.
- `description`.
- `quantity`.
- `unit`.
- `internal_unit_cost`.
- `client_unit_price`.
- `taxable`.
- `sort_order`.
- `source_type`.
- `source_id` nullable.

### `approvals`

Fields:

- `project_id`.
- `approval_type`.
- `subject_type`.
- `subject_id`.
- `requested_by`.
- `requested_from`.
- `status`.
- `response_note`.
- `requested_at`.
- `responded_at`.
- `voided_at`.
- `void_reason`.

### `change_orders`

Fields:

- `project_id`.
- `estimate_id`.
- `version_number`.
- `reason`.
- `status`.
- `amount_delta`.
- `schedule_delta_days`.
- `pdf_file_id`.
- timestamps.

### `tasks`

Fields:

- `project_id`.
- `assignee_user_id`.
- `title`.
- `description`.
- `status`.
- `priority`.
- `due_at`.
- `completed_at`.
- `client_visible`.
- timestamps.

### `checklists`

Fields:

- `project_id`.
- `type`.
- `title`.
- `items_json`.
- `assigned_to`.
- `status`.
- timestamps.

### `time_entries`

Fields:

- `project_id`.
- `user_id`.
- `category`.
- `started_at`.
- `ended_at`.
- `duration_seconds`.
- `hourly_cost_snapshot`.
- `notes`.
- `source`.
- timestamps.

### `expenses`

Fields:

- `project_id`.
- `user_id`.
- `category`.
- `vendor`.
- `amount`.
- `currency`.
- `receipt_file_id`.
- `reimbursable`.
- `approved`.
- `notes`.
- timestamps.

### `project_media`

Fields:

- `project_id`.
- `room_id` nullable.
- `wall_id` nullable.
- `category`.
- `original_file_id`.
- `markup_file_id` nullable.
- `thumbnail_file_id`.
- `caption`.
- `client_visible`.
- `captured_by`.
- `captured_at`.
- timestamps.

### `courses`

Fields:

- `title`.
- `slug`.
- `description`.
- `status`.
- `website_course_id` nullable.
- `storekit_product_id` nullable.
- `access_model`.
- `thumbnail_file_id`.
- `sort_order`.
- timestamps.

### `lessons`

Fields:

- `course_id`.
- `title`.
- `summary`.
- `content_type`.
- `media_file_id`.
- `duration_seconds`.
- `sort_order`.
- `is_preview`.
- `resource_ids`.
- timestamps.

### `course_progress`

Fields:

- `user_id`.
- `course_id`.
- `lesson_id`.
- `status`.
- `position_seconds`.
- `completed_at`.
- `notes`.
- timestamps.

Unique index:

- user + lesson.

### `entitlements`

Fields:

- `user_id`.
- `entitlement_key`.
- `source`.
- `source_reference`.
- `status`.
- `starts_at`.
- `expires_at` nullable.
- `verified_at`.
- `metadata_json`.

Sources:

- `storekit`
- `website_import`
- `admin_grant`
- `organization_assignment`
- `promotion`

### `storekit_transactions`

Server-only fields:

- `user_id`.
- `product_id`.
- `original_transaction_id`.
- `transaction_id`.
- `environment`.
- `purchase_date`.
- `expiration_date`.
- `revocation_date`.
- `status`.
- `verification_payload_hash`.
- timestamps.

### `community_posts`

Fields:

- `author_user_id`.
- `organization_id` nullable.
- `category`.
- `body`.
- `media_ids`.
- `status`.
- `visibility`.
- `moderation_state`.
- timestamps.

### `comments`

Fields:

- `post_id`.
- `author_user_id`.
- `parent_comment_id` nullable.
- `body`.
- `status`.
- `moderation_state`.
- timestamps.

### `reports`

Fields:

- `reporter_user_id`.
- `target_type`.
- `target_id`.
- `reason`.
- `details`.
- `evidence_file_ids`.
- `status`.
- `assigned_moderator`.
- `resolution`.
- timestamps.

### `user_blocks`

Fields:

- `blocker_user_id`.
- `blocked_user_id`.
- `created_at`.

Unique index:

- blocker + blocked.

### `medusa_customer_links`

Server-controlled fields:

- `appwrite_user_id`.
- `medusa_customer_id`.
- `status`.
- timestamps.

### `medusa_order_links`

Fields:

- `appwrite_user_id`.
- `project_id` nullable.
- `medusa_order_id`.
- `display_id`.
- `status_snapshot`.
- `total_snapshot`.
- `currency_snapshot`.
- `last_synced_at`.

Medusa remains authoritative.

### `notifications`

Fields:

- `user_id`.
- `type`.
- `title`.
- `body`.
- `deep_link`.
- `read_at`.
- `created_at`.

### `audit_logs`

Server-write only:

- `actor_user_id`.
- `organization_id`.
- `project_id` nullable.
- `action`.
- `target_type`.
- `target_id`.
- `before_hash`.
- `after_hash`.
- `metadata_json`.
- `created_at`.

---

## 11. Appwrite Permission Model

### General rules

- Use least privilege.
- Never use public read on private project, financial, course entitlement, client, or moderation records.
- Public read is limited to approved portfolio, active public template previews, public course previews, and public shop-facing data that does not belong in Medusa.
- Administrative API keys are used only in trusted server environments.
- Realtime subscriptions inherit resource permissions and must not be used as a bypass.
- Sensitive client and project data should use document-level or row-level permissions.
- Use Appwrite Teams or the closest installed-version equivalent for organization and project access.
- Server functions validate both authentication and business authorization.
- RBAC must be paired with stateful server-managed session controls (revocation support, absolute/idle expiry, device/session metadata, and forced logout handling for role or risk changes).
- Session state transitions (login, refresh, revoke, expire, sign-out, suspension) must be auditable and consistently enforced across API and Realtime channels.

### Suggested team model

- One Appwrite team per organization.
- Team roles: `owner`, `admin`, `professional`, `crew`, `moderator`.
- Client access is granted per project rather than making all clients organization members.
- Project membership records provide additional restrictions.
- A server function creates and updates project-specific permissions consistently.

### Security tests

- Crew cannot access internal estimate costs.
- Client cannot access internal notes.
- Student cannot access another student’s private project.
- Moderator cannot access company financials without admin role.
- Deleted or suspended user cannot receive Realtime project updates.
- Public user cannot enumerate private IDs.
- File bucket permissions match record permissions.
- Signed URLs or file preview permissions expire appropriately.
- Revoked or expired sessions cannot call protected APIs or maintain privileged Realtime subscriptions.
- Role downgrades and suspensions invalidate stale sessions fast enough to prevent privilege carryover.

---

## 12. Appwrite Storage Buckets

```text
avatars
project-original-media
project-markup-media
room-scans
design-previews
design-exports
proposal-pdfs
receipts
course-media
course-resources
community-media
portfolio-public
moderation-evidence
```

### Rules

- Separate public and private media.
- Do not place private project media in a public bucket.
- Validate MIME type and maximum file size.
- Generate thumbnails server-side where appropriate.
- Strip unnecessary metadata from public exports where required.
- Back up databases and storage.
- Define retention and deletion rules.

---

## 13. Appwrite Functions

### Required MVP functions

1. `bootstrap-user-profile`
2. `invite-organization-member`
3. `invite-client`
4. `set-project-permissions`
5. `generate-layout-calculation`
6. `generate-material-calculation`
7. `generate-cut-list`
8. `generate-proposal-pdf`
9. `request-client-approval`
10. `respond-to-approval`
11. `create-medusa-customer-link`
12. `create-project-cart`
13. `receive-medusa-webhook`
14. `verify-storekit-transaction`
15. `process-account-deletion`
16. `send-push-notification`
17. `write-audit-event`

### Later functions

- `process-room-scan`
- `generate-social-before-after`
- `moderate-community-content`
- `issue-course-certificate`
- `calculate-project-profitability`
- `import-website-entitlement`

### Function rules

- Idempotent where webhooks or retries are possible.
- Structured logging.
- Correlation IDs.
- Input validation.
- Authorization checks.
- Rate limits.
- No secrets returned to client.
- Retry-safe external calls.
- Dead-letter or failed-event handling.
- Versioned calculation formulas.

---

## 14. Medusa Integration Contract

## 14.1 Source-of-truth rule

Medusa is authoritative for:

- Product.
- Variant.
- Price.
- Region.
- Currency.
- Inventory.
- Promotion.
- Cart.
- Payment session.
- Order.
- Shipping.
- Fulfillment.
- Return.
- Refund.

Appwrite may store references and display snapshots but must not independently edit Medusa commerce state.

## 14.2 Mobile access

- Public catalog and cart calls may use the Medusa Store API with the intended publishable API key and sales channel.
- Customer-specific access must use a secure identity strategy.
- Do not put a Medusa Admin token in the application.
- Do not expose a server API key through `.plist`, source code, build logs, or client configuration.
- Store API JWT or session material must be treated as sensitive.

## 14.3 Recommended identity strategy for MVP

Appwrite is the primary user identity.

Use a backend-for-frontend pattern:

1. iOS authenticates with Appwrite.
2. iOS calls an Appwrite Function with the current user context.
3. The function resolves or creates the linked Medusa customer.
4. The function performs sensitive customer or order operations through trusted server credentials.
5. Public product and cart operations can use Store API directly where appropriate.
6. The app never asks users to create a separate Medusa password.

A custom Medusa authentication provider that validates Appwrite identity can be evaluated later. Do not implement it until the MVP integration is working and its security model is documented.

## 14.4 Product mapping

Material calculator keys map to Medusa variants through `material_product_mappings`.

Example:

```json
{
  "material_key": "mdf_1x3x8_primed",
  "medusa_product_id": "prod_...",
  "medusa_variant_id": "variant_...",
  "conversion_rule": {
    "calculated_unit": "linear_foot",
    "purchase_unit": "8ft_board",
    "rounding": "ceiling"
  }
}
```

## 14.5 Project cart

A cart can include metadata:

```json
{
  "appwrite_user_id": "user_id",
  "appwrite_project_id": "project_id",
  "design_version_id": "design_version_id",
  "material_calculation_id": "calculation_id",
  "source": "ios_project_materials"
}
```

### Rules

- User reviews quantities before checkout.
- Price and inventory are refreshed from Medusa.
- A stale calculation warning appears if the design changed.
- The project link survives order creation.
- Webhooks update the linked order summary.

## 14.6 Webhook events

Handle at minimum:

- Order placed.
- Payment authorized.
- Payment captured.
- Payment failed.
- Fulfillment created.
- Shipment created.
- Order completed.
- Order canceled.
- Refund created.
- Return requested or completed where used.

### Webhook requirements

- Verify webhook authenticity according to the installed provider.
- Use idempotency keys or event IDs.
- Store last processed event.
- Ignore duplicate delivery safely.
- Never trust client-supplied order totals.
- Update Appwrite order links and notifications.
- Preserve Medusa as authoritative.

---

## 15. StoreKit 2 and Entitlements

### Digital items

Use StoreKit for:

- Course purchases initiated in iOS.
- Paid digital lesson packs.
- Premium design templates.
- Professional in-app software subscription.
- Other digital functionality consumed in the app.

### Physical items and services

Use Medusa or the configured physical-service payment provider for:

- Material kits.
- Wall art.
- Apparel.
- Physical tools.
- Printed materials.
- In-person installation.
- In-person consultation.
- Project deposits.
- Real-world design and construction services.

### Entitlement flow

1. iOS initiates StoreKit purchase.
2. StoreKit returns a verified transaction.
3. iOS submits signed transaction data or required transaction reference to the verification function.
4. Server verifies and records transaction.
5. Server grants or updates Appwrite entitlement.
6. App reads entitlement from Appwrite.
7. Restore Purchases re-evaluates current transactions.
8. Refund or revocation removes or adjusts access according to policy.

### Website customers

A verified customer who purchased through the website may receive an imported entitlement. Maintain an auditable source reference. Do not grant access based only on an unverified email claim.

---

## 16. Offline and Synchronization Strategy

### Offline-capable records

- Draft clients.
- Draft projects.
- Measurements.
- Notes.
- Tasks.
- Checklist completion.
- Time entries.
- Photo capture queue.
- Issue reports.

### Online-required operations

- Account creation.
- Role changes.
- Sending client approvals.
- Final proposal PDF generation.
- StoreKit verification.
- Physical checkout.
- Inventory refresh.
- Final order state.
- Community publishing.
- Account deletion initiation confirmation.

### Sync rules

- Assign a client-generated mutation ID.
- Track local revision and server revision.
- Queue mutations.
- Retry with exponential backoff.
- Surface conflicts.
- Never use last-write-wins for approvals, financials, or locked design versions.
- Preserve original media until upload confirms.
- Provide a visible sync status.

---

## 17. Screen-by-Screen MVP Acceptance Criteria

## 17.1 Launch and session restoration

- Shows branded launch state without unnecessary delay.
- Restores an existing valid session.
- Routes users by role and onboarding status.
- Handles expired session cleanly.
- Does not expose a previous user’s cached private data after logout.

## 17.2 Welcome

- Communicates design, measure, estimate, build.
- Offers Sign In and Create Account.
- Allows guest browsing.
- Does not resemble a generic ecommerce landing page.

## 17.3 Account creation

- Email/password is supported through Appwrite.
- Sign in with Apple can be added based on final login options and App Store requirements.
- Terms and privacy acknowledgment is recorded.
- Validation is accessible and specific.
- No unrelated personal data is required.

## 17.4 Onboarding

- Select user type.
- Select unit system.
- Professionals can create an organization.
- Students can choose learning goal.
- Users can skip nonessential personalization.
- Completion is persisted.

## 17.5 Dashboard

- Role-aware sections.
- Working deep links.
- Accurate counts.
- Cached indicator when offline.
- No fake production statistics.

## 17.6 Project list

- Search.
- Filter by status.
- Sort by updated date or installation date.
- Create project.
- Archive project.
- Offline drafts are labeled.
- Client data remains private.

## 17.7 Create project

- Select or create client.
- Enter room and project basics.
- Save draft.
- Validation.
- No duplicate submission.
- Audit event written after successful server creation.

## 17.8 Project workspace

- Overview, Design, Estimate, Jobsite, Files, Activity.
- Role-based sections.
- Status change.
- Team and client visibility.
- Sync state.
- Deep links return to correct project.

## 17.9 Manual measurement

- Supports feet/inches and metric.
- Openings can be added.
- Net area updates.
- Verification state.
- Save offline.
- Formula disclosure.
- Safety disclaimer.

## 17.10 Tools hub

- Wall area calculator.
- Equal spacing calculator.
- Material calculator.
- Saved calculations.
- Tools connect to a project where applicable.
- Premium tools show entitlement state without deceptive gating.

## 17.11 Layout template selection

- Shows supported MVP templates.
- Includes preview and required inputs.
- Inactive templates are not selectable.
- Premium template behavior follows entitlement rules.

## 17.12 Layout result

- Displays scaled preview.
- Displays dimensions.
- Generates calculation snapshot.
- Save as design version.
- Duplicate version.
- Export request.
- No silent mutation of approved version.

## 17.13 Material result

- Shows calculated and purchase quantities.
- Shows waste.
- Shows mapped and unmapped materials.
- Refreshes Medusa price/inventory on demand.
- Add to project cart.
- Warns if design is stale.

## 17.14 Estimate editor

- Adds items.
- Uses organization defaults.
- Separates cost and client price.
- Calculates subtotal, tax, deposit, balance.
- Saves draft.
- Creates locked sent version.
- Requests PDF from server.

## 17.15 Proposal preview

- Client-facing only.
- No internal cost data.
- Share or send.
- Tracks sent state.
- Links to approval request.

## 17.16 Jobsite Mode

- Downloads project package.
- Shows approved design and cut list.
- Completes checklist.
- Starts/stops time.
- Captures progress photo.
- Reports issue.
- Queues offline changes.

## 17.17 Learn

- Shows owned course.
- Shows preview content.
- Tracks progress.
- Restore Purchases.
- Existing entitlement support.
- No Medusa checkout for digital course.

## 17.18 Shop

- Product list.
- Product detail.
- Variant selection.
- Cart.
- Shipping.
- Physical checkout.
- Order confirmation.
- Project context when relevant.
- Medusa state is authoritative.

## 17.19 Account and settings

- Profile.
- Organization settings.
- Unit system.
- Notifications.
- Purchases and entitlements.
- Orders.
- Privacy.
- Export request.
- Delete account.
- Sign out.

---

## 18. Apple Compliance Requirements

### Minimum utility

The app must ship with meaningful native tools and project workflows. Do not submit a WebView or catalog-only version.

### User-generated content

Do not enable Community until the app has:

- Filtering.
- Reporting.
- Blocking.
- Published contact information.
- Moderation operations.
- Removal workflow.

### Payments

- Digital app content and functionality use StoreKit.
- Physical goods and services consumed outside the app use non-IAP methods.
- Existing external entitlements are handled consistently with applicable App Store rules.
- Restore Purchases exists for restorable transactions.

### Account deletion

- Delete Account is easy to find in Account settings.
- It deletes or processes the full account and associated personal data except legally retained records.
- It is not merely deactivation.
- Reauthentication is allowed.
- The user is told how subscriptions and billing are affected.

### Privacy

Prepare accurate disclosures for:

- Contact information.
- User content.
- Photos and videos.
- Project addresses.
- Purchases.
- Identifiers.
- Diagnostics.
- Usage data.
- Location, only if implemented.
- LiDAR and room scan data.

### App Review

Provide:

- Active demo accounts for each meaningful role or a full demo mode.
- Sample project.
- Sample design.
- Sample estimate.
- Reviewable StoreKit products.
- Working backend.
- Review notes explaining StoreKit versus Medusa.
- Explanation of RoomPlan hardware fallback.
- Support contact.

---

## 19. Self-Hosted Production Requirements

### Proposed endpoints

```text
api.jonesdesigns.org        Appwrite
commerce.jonesdesigns.org   Medusa Store API
admin.jonesdesigns.org      Administrative web dashboard
```

Names can change, but the iOS build must use production HTTPS endpoints.

### Required controls

- TLS.
- Reverse proxy.
- Firewall.
- Rate limits.
- Separate development and production environments.
- Automated Appwrite database and storage backups.
- Automated Medusa database backup.
- Monitoring.
- Central logs.
- Error tracking.
- Update and migration plan.
- SMTP for verification and recovery.
- APNs configuration.
- Secret management.
- Recovery runbook.
- Tested restore procedure.

### Prohibited

- Private LAN IP in production app.
- Self-signed production certificate.
- Database port exposed publicly.
- Production admin dashboard with default credentials.
- Production secrets in Git.
- Same credentials for development and production.
- No backup.
- Backend unavailable during App Review.

---

## 20. MVP Scope

### Include

- Native SwiftUI shell.
- Appwrite authentication.
- Role-based onboarding.
- Professional dashboard.
- Clients.
- Projects.
- Rooms and walls.
- Manual measurement.
- Wall-area calculator.
- Equal-spacing calculator.
- Three reliable layout templates.
- Material calculator.
- Design versions.
- Basic cut list.
- Estimate builder.
- Proposal PDF generation.
- Basic client approval.
- Jobsite checklist.
- Time entry.
- Project media.
- Basic course entitlement and player.
- Medusa physical shop and project cart.
- Account deletion.
- Offline draft and field capture.
- Tests and documentation.

### Exclude until later

- Full freeform CAD.
- Automated waste optimization.
- AI-generated designs.
- General contractor marketplace.
- Full community posting.
- Advanced client chat.
- Multi-company marketplace.
- Full accounting integration.
- RoomPlan if it delays a stable manual-measurement MVP.
- Android.
- iPad-specific advanced editing, unless it falls out naturally from adaptive SwiftUI.

---

## 21. Phased Build Plan

### Phase 0 — Audit and architecture

- Inspect current Xcode project.
- Inspect installed Appwrite version.
- Inspect Medusa version and plugins.
- Inventory existing endpoints and schemas.
- Identify reused assets.
- Create environment strategy.
- Produce dependency and risk report.
- Do not write production data.

### Phase 1 — Foundation

- Design system.
- Navigation shell.
- Dependency container.
- Appwrite client.
- Medusa client.
- StoreKit manager shell.
- Local persistence.
- Logging.
- Error model.
- Feature flags.
- Unit-test target.

### Phase 2 — Identity and roles

- Authentication.
- Session restoration.
- Profile.
- Organization.
- Membership.
- Onboarding.
- Account settings.
- Delete-account request.

### Phase 3 — Projects

- Clients.
- Projects.
- Rooms.
- Walls.
- Manual measurement.
- Project files.
- Offline drafts.

### Phase 4 — Design tools

- Area calculator.
- Spacing calculator.
- Three layout templates.
- Material calculator.
- Design versions.
- Cut-list draft.

### Phase 5 — Estimates and approvals

- Estimate editor.
- Proposal PDF.
- Approval request.
- Client view.
- Change-safe version locking.

### Phase 6 — Jobsite

- Download project.
- Checklist.
- Time tracking.
- Photo capture.
- Offline mutation queue.
- Sync conflicts.

### Phase 7 — Commerce

- Medusa product browsing.
- Project cart.
- Checkout.
- Orders.
- Webhook sync.
- Product mapping.

### Phase 8 — Learning and StoreKit

- Course catalog.
- Lesson player.
- Progress.
- StoreKit purchase.
- Server verification.
- Restore purchases.
- Website entitlement import.

### Phase 9 — Hardening and release

- Security tests.
- Permission tests.
- Accessibility.
- Localization readiness.
- Performance.
- Crash handling.
- App Review demo accounts.
- Privacy disclosure worksheet.
- TestFlight.

---

## 22. Definition of Done

A feature is not complete unless:

- It compiles with no new warnings.
- It has loading, empty, success, and error states.
- Authorization is enforced server-side.
- Offline behavior is defined.
- Accessibility labels are present.
- Analytics or logging avoids sensitive data.
- Unit tests cover calculation or business logic.
- UI tests cover a critical user path where practical.
- Documentation is updated.
- No secrets are committed.
- Acceptance criteria pass.
- Error paths have been tested.
- The feature works on a physical device where hardware integration is involved.

---

# 23. Master Cursor Implementation Prompt

Copy the prompt below into Cursor at the root of the iOS repository.

```text
You are the senior iOS architect and backend-integration engineer for a native application called Jones Designs Studio.

PRIMARY OBJECTIVE

Turn the existing Jones Designs iOS project into a native professional accent-wall design, estimating, project-management, learning, and physical-commerce application. This must not be a website wrapper and must not have a rap, music, nightlife, graffiti, or entertainment-app design language.

PRODUCT PURPOSE

Jones Designs Studio helps DIY students, professional accent-wall designers, interior designers, installers, clients, and Jones Designs administrators:

- Create clients and projects.
- Measure walls manually and later with RoomPlan.
- Build accent-wall layouts.
- Calculate spacing and materials.
- Generate cut lists.
- Build estimates and proposals.
- Obtain client approvals.
- Run jobs through Jobsite Mode.
- Track time, expenses, photos, and completion.
- Consume course content.
- Purchase physical products and project materials.
- Access role-appropriate workflows.

ARCHITECTURE OWNERSHIP

1. Appwrite is the primary identity and application backend.
2. Medusa v2 is the exclusive source of truth for physical commerce.
3. StoreKit 2 is the exclusive iOS purchase system for digital content and app functionality.
4. Never duplicate authoritative Medusa price, inventory, cart, order, payment, shipping, fulfillment, return, or refund state in Appwrite.
5. Appwrite may store external IDs and display snapshots for linked project context.
6. Never ship Appwrite server API keys or Medusa Admin credentials in the iOS app.
7. Never use a private LAN address in the production configuration.
8. Do not build a WebView-based app.
9. Do not touch production data until the schema and migration plan are reviewed.
10. Do not invent course prices, products, or backend identifiers.

REQUIRED FIRST ACTION: PHASE 0 AUDIT

Before changing code:

1. Inspect the repository structure.
2. Identify the Xcode project, targets, bundle identifier, deployment target, Swift version, package dependencies, build settings, assets, and existing architecture.
3. Identify whether the code currently uses SwiftUI, UIKit, or a mixture.
4. Search for Appwrite, Medusa, StoreKit, Stripe, Cloudinary, Firebase, Supabase, hard-coded URLs, API keys, and temporary data.
5. Inspect all environment and configuration files.
6. Identify test targets.
7. Determine the installed Appwrite server version from the project configuration or ask for it if it cannot be determined.
8. Determine the Medusa version and existing plugins from the backend repository or ask for the backend path if it is not present.
9. Produce a concise audit report with:
   - Current architecture.
   - Reusable work.
   - Conflicts with this specification.
   - Security risks.
   - Missing information.
   - Proposed file changes.
   - Exact first implementation milestone.
10. Stop and request approval before destructive refactoring, production schema changes, or deleting existing code.

Do not ask questions that can be answered by inspecting the repository.

IMPLEMENTATION APPROACH

Use:

- SwiftUI.
- Swift Concurrency with async/await.
- Feature-based modular organization.
- Protocol-driven dependency injection.
- Repository layer.
- Central application error type.
- Central environment configuration.
- Keychain for sensitive session material.
- SwiftData or an appropriate local database for offline cache and queued mutations.
- URLSession for Medusa REST calls unless an approved compatible client is already present.
- The Appwrite Apple SDK version that matches the installed self-hosted Appwrite server.
- StoreKit 2.
- OSLog without sensitive user information.
- XCTest and XCUITest.

PROHIBITED

- Force unwraps in production paths.
- Real secrets in source code or .plist.
- Hard-coded production endpoints inside feature views.
- Medusa Admin calls from the iOS client.
- Appwrite server SDK or server API key inside iOS.
- Role checks only in the UI.
- Public permissions on private project records.
- Placeholder payment success screens that are not connected to a real state.
- Fake production metrics.
- Silent catch blocks.
- Replacing approved design versions.
- Last-write-wins for approvals, estimates, locked designs, or financial records.
- A general-purpose freeform CAD editor in MVP.
- Enabling public community posting before moderation is complete.

DESIGN DIRECTION

The interface must be:

- Architectural.
- Premium.
- Minimal.
- Black and charcoal with white text and a restrained warm stone/champagne accent.
- Photography-led.
- Precise and spacious.
- Accessible.
- Suitable for a design professional at a client property or jobsite.

Do not use:

- Waveforms.
- Neon club visuals.
- Graffiti.
- Record, microphone, equalizer, or music motifs.
- Excessive glassmorphism.
- Tiny low-contrast text.
- Decorative animation that interferes with field work.

ROLE MODEL

Support:

- guest
- student
- professional
- crew
- client
- moderator
- admin
- owner

All private operations require server-side authorization.

NAVIGATION

Professional:
- Dashboard
- Projects
- Tools
- Shop
- Account

Student:
- Dashboard
- Projects
- Tools
- Learn
- Account

Crew:
- Today
- Jobs
- Capture
- Messages
- Account

Client:
- My Project
- Designs
- Approvals
- Messages
- Account

MVP FEATURES IN ORDER

1. App foundation and design system.
2. Appwrite authentication and session restoration.
3. Role-based onboarding.
4. Profiles, organizations, and memberships.
5. Clients and projects.
6. Rooms, walls, openings, and manual measurements.
7. Wall-area calculator.
8. Equal-spacing calculator.
9. Three reliable layout templates:
   - board and batten
   - vertical slat
   - geometric
10. Design versions.
11. Material calculator.
12. Basic cut list.
13. Estimate builder.
14. Server-generated proposal PDF.
15. Client approval.
16. Jobsite checklist, time entry, and project media.
17. Offline draft and mutation queue.
18. Medusa physical catalog, project cart, checkout, and order status.
19. Course catalog, lesson progress, StoreKit entitlement, and Restore Purchases.
20. Account deletion.
21. Testing, security hardening, accessibility, and TestFlight preparation.

APPWRITE DATA MODEL

Use the complete PRD in docs/JONES_DESIGNS_STUDIO_PRD.md as the source of truth.

At minimum, implement schemas or migration definitions for:

- profiles
- organizations
- organization_members
- clients
- projects
- project_members
- rooms
- walls
- openings
- room_scans
- design_templates
- design_versions
- material_calculations
- material_product_mappings
- cut_lists
- estimates
- estimate_items
- approvals
- change_orders
- tasks
- checklists
- time_entries
- expenses
- project_media
- courses
- lessons
- course_progress
- entitlements
- storekit_transactions
- community_posts
- comments
- reports
- user_blocks
- medusa_customer_links
- medusa_order_links
- notifications
- audit_logs

Important:

- Inspect the installed Appwrite version.
- Use the matching current database API and naming.
- Generate repeatable schema setup or migration scripts.
- Do not create production data automatically.
- Include indexes.
- Include permissions.
- Include rollback or manual recovery instructions.
- Use least privilege.
- Private project files must never use public buckets.

MEDUSA INTEGRATION

Medusa owns physical commerce.

Use:

- Store API for storefront operations.
- A publishable API key scoped to the iOS sales channel where appropriate.
- An Appwrite Function or backend-for-frontend for sensitive customer and order operations.
- Appwrite as the primary identity.
- A server-controlled appwrite_user_id to medusa_customer_id link.
- Project metadata on carts and linked order summaries.
- Webhook processing with idempotency.
- Price and inventory refresh before checkout.

Do not:

- Put a Medusa Admin key in iOS.
- Ask the user to create a separate Medusa password for MVP.
- Trust client-supplied totals.
- Treat an Appwrite order snapshot as authoritative.
- Use Medusa checkout to unlock digital course content or app functionality.

STOREKIT

Use StoreKit 2 for:

- Digital course purchases initiated in iOS.
- Premium digital tools.
- Professional app subscriptions.

Implement:

- Product loading.
- Purchase.
- Verification.
- Appwrite verification function.
- Entitlement persistence.
- Restore Purchases.
- Revocation and refund handling.
- Loading and failure states.
- Test configuration.

Existing verified website buyers can receive an imported entitlement. Do not grant access based only on an email claim.

OFFLINE

Implement offline support for:

- Draft clients.
- Draft projects.
- Measurements.
- Notes.
- Tasks.
- Checklist completion.
- Time entries.
- Photo capture queue.
- Issue reports.

Online is required for:

- Sending approvals.
- Final proposal generation.
- Checkout.
- Current inventory.
- StoreKit server verification.
- Community publishing.
- Account deletion confirmation.

Use mutation IDs, revision tracking, visible sync state, retry with backoff, and explicit conflict handling.

CALCULATOR QUALITY

All calculators must:

- Use normalized base units internally.
- Support feet/inches and metric.
- Display formulas or assumptions.
- Use versioned formulas.
- Validate impossible values.
- Handle fractional inches.
- Warn about rounding drift.
- Save a calculation snapshot.
- State that quantities and measurements must be verified before purchasing or cutting.

APP STORE REQUIREMENTS

Build for App Store compliance:

- Native utility beyond the website.
- StoreKit for digital purchases.
- Non-IAP payment for physical goods and real-world services.
- Delete Account in settings.
- Guest browsing where account features are not required.
- Accurate permission purpose strings.
- Restore Purchases.
- Reviewable demo accounts or demo mode.
- No community launch without filtering, reporting, blocking, moderation, and published support contact.
- No private project data in analytics or logs.

DELIVERABLES FOR EACH PHASE

At the end of every phase, provide:

1. What changed.
2. Files created.
3. Files modified.
4. Schema changes.
5. Configuration required.
6. Tests added.
7. Commands run.
8. Build result.
9. Known issues.
10. Security review.
11. Exact next step.

WORK STYLE

- Work in small compilable increments.
- Run the build after meaningful changes.
- Fix warnings introduced by the work.
- Do not rewrite unrelated working code.
- Preserve existing brand assets unless they are technically unusable.
- Prefer working vertical slices over empty screens.
- Use fixtures only in preview and test configurations.
- Keep production and preview data paths separate.
- Add comments only where they explain non-obvious business or security logic.
- Update documentation as implementation changes.
- Be explicit when a backend value or credential is required.

FIRST IMPLEMENTATION MILESTONE AFTER AUDIT

After the audit is approved, implement only:

- Environment configuration.
- Design tokens and reusable components.
- App router.
- Dependency container.
- Appwrite client wrapper.
- Session state.
- Welcome, Sign In, Create Account, and role onboarding.
- Professional tab shell.
- Student tab shell.
- Crew tab shell.
- Client tab shell.
- Account settings shell.
- Unit tests for routing and session state.
- .env.example or xcconfig templates containing placeholders only.
- Setup instructions.

Do not implement Medusa checkout, StoreKit purchasing, production schema mutations, RoomPlan, or public community in the first milestone.

Before coding, create or update these repository documents:

- docs/JONES_DESIGNS_STUDIO_PRD.md
- docs/ARCHITECTURE.md
- docs/BACKEND_CONTRACT.md
- docs/SECURITY.md
- docs/IMPLEMENTATION_STATUS.md
- docs/APP_STORE_CHECKLIST.md

Begin with the Phase 0 audit now.
```

---

## 24. Information Cursor Will Eventually Need

Do not place secrets in chat or source control. Prepare the following values in a secure secret manager or local untracked configuration:

### Appwrite

- Production endpoint.
- Development endpoint.
- Project ID.
- Installed version.
- Database ID.
- Bucket IDs.
- Function IDs.
- APNs configuration status.
- SMTP configuration status.

### Medusa

- Production Store API endpoint.
- Development Store API endpoint.
- Publishable API key for iOS sales channel.
- Region ID.
- Sales channel ID.
- Currency.
- Payment provider.
- Shipping provider.
- Webhook secret or verification method.
- Backend repository path.

### Apple

- Bundle identifier.
- Apple Developer team ID.
- StoreKit product IDs.
- APNs key or certificate.
- App Store Connect app record.
- Privacy policy.
- Terms of use.
- Support URL.
- Demo account plan.

### Brand

- Final app name.
- Approved logo.
- App icon assets.
- Brand color approval.
- Course catalog approval.
- Physical product catalog.
- Service package pricing.
- Tax and currency settings.
- Default measurement system.

---

## 25. Exact Next Step

1. Save this document as `docs/JONES_DESIGNS_STUDIO_PRD.md` in the iOS repository.
2. Open the repository root in Cursor.
3. Paste the Master Cursor Implementation Prompt.
4. Allow Cursor to complete only the Phase 0 audit.
5. Review the audit before allowing refactoring or backend schema changes.
