# Screen Spec: S-F01-05 Pickup request detail

| Field | Value |
|---|---|
| Screen ID | S-F01-05 |
| Screen name | Pickup request detail |
| Actor | Supplier |
| Priority | Must in Screen List · Should for status and management in W4 · Could for live tracking/ETA in W4 |
| Feature | F-01 Supplier Onboarding & Pickup Management |
| Activity diagrams | [AD-UC-04](../../activity/AD-UC-04.md) and [SD-UC-04](../../use-case/SD-UC-04.md), W1 FR-01-15–FR-01-20 |
| Mockup images | `img/S-F01-05-default.png` (default), `img/S-F01-05-default-numbered.png`, four state images and four numbered state images (section 2) |
| Frame width | 370px screen inside a 390 × 844 device frame (team convention). The five supplied exports are 1680 × 3120 pixels, including the surrounding margin and state caption. |
| Figma frame | ReFeed APP: supplied exports captioned "S-F01-05 · Trạng thái 1/5" to "S-F01-05 · Trạng thái 5/5"; the five supplied images are the visual reference for this spec |
| Status | Draft · W0/W1 reviewed at [3fead6e](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/tree/3fead6e707f5e4c01d313834b66c3c262fb095eb) |

## 1. Purpose

Navigation follows the [Screen List](../screen-list.md) and [Screen Transition](../screen-transition.md#1-supplier). [W0 BR-03](../../function-list/w0-scope.md#business-rules) is the modification rule used by this spec. AD-UC-04’s BR-01-PICKUP-CANCELLATION label names the same behaviour using an older rule identifier. The catalogue marks the screen Must. [W4](../../function-list/w4-priorities.md) ranks FR-01-15–FR-01-19 Should and live tracking/ETA (FR-01-20) Could.

**Shown when:** the supplier selects their request on S-F01-04, opens the next-pickup shortcut on S-F00-02, or returns from S-F01-03 after rescheduling. The screen shows the selected request's current status, collection appointment, pickup location, estimated quantity, assigned driver/vehicle when available and last update.

**The user leaves this screen when:** they return to S-F01-04 using Back or "Về danh sách yêu cầu", open S-F01-03 through "Đổi lịch thu gom", or select another area in the bottom navigation. Cancellation is confirmed in a modal on this screen and then shown as Success; it is not a separate screen.

## 2. Mockup

![S-F01-05](img/S-F01-05-default.png)

**Numbered:** each number is the # of the element inventory in section 3. Back (23), the header (1–3) and bottom navigation (14) appear in all five states. Empty message (15), Loading placeholders (16), Dispatch-lock message (17) and Cancellation confirmation (18) appear on their respective state images. Default includes management buttons (11–12); Empty and Success have the return button (13). Success replaces the four-step timeline (5) with a terminal cancellation note and omits the assignment card (9). The separate cancellation overlay below shows the modal summary and controls (19–22). Numbers and leaders are documentation annotations added to copies of the supplied images; the caption below the phone is not product UI.

| Default, numbered | Empty, numbered | Loading, numbered | Error, numbered | Success, numbered |
|---|---|---|---|---|
| ![S-F01-05 default numbered](img/S-F01-05-default-numbered.png) | ![S-F01-05 empty numbered](img/S-F01-05-empty-numbered.png) | ![S-F01-05 loading numbered](img/S-F01-05-loading-numbered.png) | ![S-F01-05 error numbered](img/S-F01-05-error-numbered.png) | ![S-F01-05 success numbered](img/S-F01-05-success-numbered.png) |

| State | Image |
|---|---|
| Default | [`img/S-F01-05-default.png`](img/S-F01-05-default.png) |
| Empty | [`img/S-F01-05-empty.png`](img/S-F01-05-empty.png) |
| Loading | [`img/S-F01-05-loading.png`](img/S-F01-05-loading.png) |
| Error | [`img/S-F01-05-error.png`](img/S-F01-05-error.png) (the request has been dispatched, so rescheduling and cancellation are locked) |
| Success | [`img/S-F01-05-success.png`](img/S-F01-05-success.png) (cancellation has been confirmed) |
| Cancellation modal | [`img/S-F01-05-cancel-modal.png`](img/S-F01-05-cancel-modal.png) |

Colours, fonts and corners follow the design tokens in
[ui-conventions.md](../ui-conventions.md#6-design-tokens). The five state images show Trang chủ selected. The expected section is Thu gom. This spec uses Ví của tôi, the label on the current Supplier home and wallet. The shared UI conventions still use Tích lũy. The cancellation overlay uses the Thu gom selected state and the older wallet label. The location label varies across the state images (see §9).

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
|---|---|---|---|---|---|
| 1 | Status bar | Device chrome | static mockup time "10:31", three dots and the small vertical battery indicator | Yes | none; device chrome, not pickup data |
| 2 | Title | Header | static: "Chi tiết yêu cầu" | Yes | none; Back #23 immediately to its left |
| 3 | Context line | Text | `pickup.id` · `supplier.id`; example "PK-00125 · SUP-00125" | Yes | `PK-` / `SUP-` + 5 digits; retain only identifiers already known to the signed-in user while fetching |
| 4 | Current status | Card with badge and explanation | `pickup.status` maps Requested to “Đã gửi yêu cầu”, Driver Assigned to “Đã phân tài xế”, Arrived to “Đã đến”, Completed to “Hoàn tất” and Cancelled to “Đã hủy”. | No | Show the recorded status with text and icon. |
| 5 | Pickup progress | Timeline / terminal note | "Đã gửi" → "Phân tài xế" → "Đã đến" → "Hoàn tất"; after cancellation: "Yêu cầu kết thúc sau khi bạn hủy" | No | highlight only the recorded step; cancellation is a separate terminal branch, not completed progress |
| 6 | Collection appointment | Card | "Lịch thu gom"; `pickup.scheduled_date` · `pickup.time_window` | No | `dd/MM/yyyy · HH:mm–HH:mm`; retained after cancellation as historical information |
| 7 | Pickup location | Card / text | `supplier.business_name`, `pickup.location.address`; Default label "Điểm thu gom"; Error/Success label "Điểm phát sinh (Point-of-Origin)" | No | show the selected request's location; label consistency remains open question 3 |
| 8 | Estimate and notes | Text within location card | "Ước tính " + `pickup.estimated_volume_min/max` · `pickup.notes` | No | whole-kg range, e.g. "30 - 50 kg"; no note = "Không có ghi chú" |
| 9 | Driver and vehicle | Card | "Tài xế và xe"; `driver.id`, `driver.name`, `vehicle.plate`; before assignment: "Chưa phân tài xế và xe" | No | Default has no assigned resources; Error shows D018 · Nguyễn Văn An and Xe 29C-123.45; hidden in the supplied Success image |
| 10 | Last update / cancellation time | Text | "Cập nhật " + `pickup.last_status_update_at`; after cancellation: "Đã hủy lúc " + `pickup.cancelled_at` | No | `HH:mm · dd/MM/yyyy`; Default below the cards, Error inside the assignment card, Success below the location card |
| 11 | Đổi lịch thu gom | Secondary button | static label | No | Requested only; recheck eligibility and open S-F01-03 in edit mode |
| 12 | Hủy yêu cầu thu gom | Secondary button | static label | No | Requested only; opens the cancellation modal without cancelling immediately; no destructive fill on the parent screen |
| 13 | Về danh sách yêu cầu | Secondary button | static label | No | Empty and Success; opens S-F01-04; Back #23 provides the same destination in all states |
| 14 | Bottom navigation | Navigation | static: "Trang chủ" · "Thu gom" · "Ví của tôi" · "Xanh" · "Hồ sơ" | Yes | supplied images highlight Trang chủ; expected current area is Thu gom (section 9); targets at least 44 × 56px |
| 15 | Unavailable request | Empty card | document icon; "Không tìm thấy yêu cầu" — "Yêu cầu không còn khả dụng. Về danh sách để chọn lại." | No | show after a confirmed unavailable/missing record result; do not expose another supplier's request details |
| 16 | Loading placeholders | Skeleton cards with text | three placeholder cards; "Đang tải chi tiết yêu cầu…" | No | no fabricated status, appointment, resource or eligibility; skeletons are not tappable |
| 17 | Dispatch-lock message | Error banner | alert icon; "Yêu cầu đã được điều phối" — "Bạn không thể đổi lịch hoặc hủy yêu cầu lúc này." | No | display the latest confirmed assignment/status; remove edit/cancel buttons; a rejected operation does not change the appointment |
| 18 | Cancellation confirmation | Success banner | check icon; "Đã hủy yêu cầu thu gom"; `pickup.id` · `pickup.cancelled_at` | No | server-confirmed cancellation only; do not show on modal dismissal or an unconfirmed/failed cancellation |
| 19 | Cancellation summary | Modal text | selected `pickup.id`, scheduled date/window and the consequence of cancellation | In modal | identify the selected request; explain that it will not be dispatched |
| 20 | Cancellation overlay | Modal | "Hủy yêu cầu thu gom?"; summary #19 and actions #21–22 | On cancel | overlay of this screen, not a separate Screen ID; focus trapped and background inert |
| 21 | Về chi tiết yêu cầu | Modal secondary button | static label | In modal | closes without changes and restores focus to #12 |
| 22 | Hủy yêu cầu thu gom | Modal destructive button | static label; busy "Đang hủy yêu cầu…" | In modal | recheck ownership and Requested status; prevent duplicate submission; only final confirmation submits cancellation |
| 23 | Back | Header icon button | left chevron; accessible label "Về danh sách yêu cầu" | Yes | 44 × 44px; opens S-F01-04 without modifying the request; inert behind an open modal |

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Header "Chi tiết yêu cầu", "PK-00125 · SUP-00125", and Back. Status "Đã gửi yêu cầu" — "ReFeed đang sắp xếp chuyến thu gom". Four-step progress with only "Đã gửi" checked. "Lịch thu gom": 25/09/2026 · 08:00–10:00. "Điểm thu gom": Quán Phở Hàng Bài, 12 Hàng Bài, Hoàn Kiếm, "Ước tính 30 - 50 kg · Không có ghi chú". Assignment card "Tài xế và xe" — "Chưa phân tài xế và xe". "Cập nhật 10:12 · 24/09/2026". Outlined "Đổi lịch thu gom" and "Hủy yêu cầu thu gom" above bottom navigation; no footer return button. | Own request loaded successfully with status Requested |
| Empty (no data) | Same header and known ID context. Document-icon card "Không tìm thấy yêu cầu" — "Yêu cầu không còn khả dụng. Về danh sách để chọn lại." No status, progress, appointment, location or assignment cards. Footer "Về danh sách yêu cầu" and bottom navigation remain. | Request lookup confirms that the selected record is missing or unavailable to this supplier |
| Loading | Same header and known IDs; "Đang tải chi tiết yêu cầu…" and three grey skeleton cards. No status, progress, management buttons or footer return button. Back and bottom navigation remain available while fetching. | Selected request details are being fetched or refreshed |
| Error | Red alert "Yêu cầu đã được điều phối" — "Bạn không thể đổi lịch hoặc hủy yêu cầu lúc này." Status "Đã phân tài xế" — "Tài xế đang chuẩn bị thu gom". Assignment card is placed before progress: D018 · Nguyễn Văn An, Xe 29C-123.45, "Cập nhật 10:24 · 25/09/2026". Progress highlights Đã gửi and Phân tài xế; later steps remain grey. Appointment remains 25/09/2026 · 08:00–10:00; location card label is "Điểm phát sinh (Point-of-Origin)" with the same supplier, address and 30 - 50 kg estimate. Edit/cancel and footer return buttons are absent; Back and bottom navigation remain. | A reschedule/cancel attempt is rejected because dispatch has locked the request (BR-03, FR-01-16, AD-UC-04 d2 [no]) |
| Success / confirmation | Green banner "Đã hủy yêu cầu thu gom" — "PK-00125 · 10:31 · 24/09/2026". Status card "Đã hủy" — "Yêu cầu sẽ không được điều phối"; terminal note "Yêu cầu kết thúc sau khi bạn hủy" replaces the four-step timeline. Appointment remains 25/09/2026 · 08:00–10:00 as historical data. "Điểm phát sinh (Point-of-Origin)" retains the supplier, address, estimate and notes. "Đã hủy lúc 10:31 · 24/09/2026"; no assignment or management buttons. Footer "Về danh sách yêu cầu" and bottom navigation remain. | Cancellation is confirmed and the request is saved as Cancelled |

The cancellation fixture (24/09/2026) and dispatch-lock fixture (25/09/2026) illustrate different outcomes for the same example ID. For detail-fetch failures, use the shared load-error and retry convention. Reserve “Không tìm thấy yêu cầu” for a confirmed unavailable record and the dispatch-lock message for a rejected modification. The transport-error presentation has no dedicated mockup.

## 5. Interactions and navigation

**Cancellation modal (separate mockup in §2).** title "Hủy yêu cầu thu gom?"; summary #19 identifies PK-00125, 25/09/2026 and khung giờ 08:00–10:00. Body: "Yêu cầu sẽ không được đưa vào lịch điều phối. Bạn có thể đặt lịch thu gom mới sau này." Secondary "Về chi tiết yêu cầu"; destructive "Hủy yêu cầu thu gom". The modal copy and action labels follow the separate mockup. The summary uses the selected request's values.

| # | Element | User action | System response | Goes to screen |
|---|---|---|---|---|
| 1 | Request details | open / return from rescheduling | Fetch the selected owned request and current modification rules (FR-01-15). After a confirmed reschedule, show the saved appointment. | stays (loading, then loaded detail, unavailable or load error) |
| 2 | Đổi lịch thu gom | tap (Requested) | Open the same request in the prefilled edit form. Recheck ownership and Requested status on save under BR-03. On success update the existing request; if dispatch has already locked it, return the lock result. Refresh the detail (FR-01-16/17). | S-F01-03 → S-F01-05 |
| 3 | Hủy yêu cầu thu gom | tap (Requested) | Opens modal #20; makes no change yet | stays (modal) |
| 4 | Về chi tiết yêu cầu / Escape (modal) | dismiss | Closes the modal, leaves the request unchanged and restores focus | stays |
| 5 | Hủy yêu cầu thu gom (modal) | confirm | Check ownership and current Requested status at final submission under BR-03. Submit once and show the confirmed result or rejection (FR-01-16/17). A successful change triggers the schedule/log update and collector alert (FR-01-18/19). | stays (submitting, then success or error) |
| 6 | Back | tap | Opens the request list without rescheduling or cancelling; refreshes changed records on return | S-F01-04 |
| 7 | Về danh sách yêu cầu | tap (empty or success) | Opens the supplier's request list | S-F01-04 |
| 8 | Detail content | scroll | Reveals long location/note content while header and available footer/navigation remain fixed | stays |
| 9 | Trang chủ | tap | Opens the supplier home | S-F00-02 |
| 10 | Thu gom | tap | Opens the supplier's request list | S-F01-04 |
| 11 | Ví của tôi | tap | Opens loyalty and payout balance | S-F05-01 |
| 12 | Xanh | tap | Opens the supplier's Green Profile | S-F05-02 |
| 13 | Hồ sơ | tap | Opens Supplier account. The Point-of-Origin profile is available from that screen. | S-F01-06 |
| 14 | View status (Could extension) | request tracking when available | Retrieve tracking and driver ETA, with current status, appointment, assigned resources and last update (FR-01-20). The control and layout are pending design. | stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Check the supplier role and ownership on detail reads and final writes. Treat a request unavailable to this supplier as unavailable detail. | FR-06-04, screen ownership rule |
| SR-002 | Only Requested is eligible for supplier rescheduling or cancellation. Fetch the current rule on opening detail and recheck status at final submission. When dispatch wins the race, reject the change, preserve the stored schedule and return current status and assignment. | BR-03, FR-01-15/16/17, FR-02-06, AD-UC-04 d2 |
| SR-003 | Open S-F01-03 in edit mode to reschedule. Replace the current appointment with the confirmed saved time window for the same pickup ID. | FR-01-17, Screen Transition §1 |
| SR-004 | Cancellation requires the parent-screen modal; destructive styling appears only on its final confirmation button. Dismissal does not modify the request. | Screen List, Modals; ui-conventions §3 |
| SR-005 | Use the dispatch-lock banner for a request locked by dispatch. Other ineligible statuses keep management actions unavailable and use status-appropriate feedback. Show cancellation confirmation only after the saved result. An accepted reschedule or cancellation updates the central schedule/logs in parallel with the collector alert. | FR-01-16/17/18/19, SD-UC-04 |
| SR-006 | Show the returned status, appointment, assignment and last update read-only. Live tracking and ETA are the Could extension. | FR-01-15/20, W4, open question 7 |
| SR-007 | Represent Cancelled as a terminal outcome. Retained appointment and location describe the cancelled pickup for reference. | FR-01-17, ui-conventions §3 |
| SR-008 | Back and the footer return action open S-F01-04. This screen does not open a transaction receipt directly. | Screen List; Screen Transition, Supplier |
| SR-009 | After rescheduling, show the saved appointment for the same pickup. The draft UI retains the Requested badge for an eligible reschedule. The stored-status question remains open in §9. | FR-01-17, AD-UC-04, ui-conventions §3 |
| SR-010 | Mark Thu gom as active and use the current supplier navigation targets in §5. | Screen Transition, S-F00-02, S-F05-01 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-01-15 | Fetches status and modification rules for the selected owned pickup. |
| FR-01-16 | Shows the dispatch-lock explanation while preserving the confirmed appointment. |
| FR-01-17 | Opens rescheduling in edit mode or confirms cancellation, then shows the saved result for the same pickup. |
| FR-01-18 | Updates the central schedule and logs after an accepted change. |
| FR-01-19 | Sends the schedule-update alert to UCO Collectors in parallel with FR-01-18. |
| FR-01-20 | Supports the Could extension for live tracking and driver ETA. |
| FR-02-06 | Supplies the Driver Assigned state that triggers the BR-03 lock. |
| FR-06-04 | Applies role permission on reads and updates. SR-001 specifies ownership. |

## 8. Responsive and accessibility notes

- Smallest supported width: 360px; addresses, supplier/driver names and notes wrap without hiding IDs, appointment values or actions.
- Designed on a 370 × 824 screen inside a 390 × 844 device frame; detail content scrolls above the fixed navigation and state-dependent footer. Supplied full-article exports are 1680 × 3120 pixels, including margins and captions.
- Touch targets at least 44 × 44px: Back has a 44 × 44px target, management and return buttons at least 44px high, and bottom-nav items at least 44 × 56px. Back has the accessible name "Về danh sách yêu cầu".
- Badges, lock errors and cancellation confirmation use text and icons as well as colour. Announce loading and results; skeletons are decorative and non-interactive. The cancellation modal traps focus, keeps the background inert and restores focus when dismissed.
- Body text contrast at least 4.5:1. Use an accessible selected-state label for the actual navigation area; the supplied active-tab mismatch remains an open question.

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: all five images highlight Trang chủ, although this detail belongs to Thu gom. Should the active tab be corrected?] | No for this draft; yes for final navigation styling | Open. Preserve the supplied images; expected implementation highlights Thu gom. |
| 2 | Which wallet label is used? | No | Use Ví của tôi → S-F05-01, matching the current Supplier home and wallet. The modal mockup and shared conventions still use Tích lũy. |
| 3 | [NEEDS CLARIFICATION: Default uses Điểm thu gom, while Error/Success use Điểm phát sinh (Point-of-Origin). Which location-card label should be shared across states?] | No for this draft | Open. Preserve the supplied wording; ui-conventions currently introduces the domain term as Điểm phát sinh (Point-of-Origin). |
| 4 | Which mockup defines the cancellation modal? | No | The separate cancellation PNG provides the visual reference and the action labels in §5. |
| 5 | Which screen is Supplier home? | No | Closed by Screen List and Transition. Trang chủ opens S-F00-02. |
| 6 | [NEEDS CLARIFICATION: AD-UC-04 uses Updated after rescheduling, but the shared UI status catalogue omits it. Is it an event or a stored status?] | Yes for the implementation state model | Open. Default: keep Requested after an eligible reschedule and show the confirmed new appointment; do not add Updated to the UI catalogue in this spec alone. |
| 7 | What is the live tracking and ETA layout? | No for the pictured states | W4 ranks FR-01-20 Could. AD/SD-UC-04 define the View status path. The state images cover assignment and last update. The control and layout for the extension remain open. |
| 8 | [NEEDS CLARIFICATION: is there a cancellation cutoff or penalty before driver dispatch?] | No for this draft | Open. Apply the Requested-only eligibility rule in BR-03. Any additional cutoff or penalty requires a business decision. |
| 9 | [NEEDS CLARIFICATION: how long does the inline cancellation-confirmation banner remain visible?] | No | Open. Do not infer a four-second toast timeout; the Cancelled status and cancellation time remain after the banner is cleared. |
| 10 | [NEEDS CLARIFICATION: should ui-conventions document the Back-header pattern used here and on S-F02-04 / S-F03-02?] | No for this draft | Open. Back beside the title follows the approved design; the shared text-only-header note needs reconciliation by the conventions owner. |

---

## Completion checklist

- [x] The mockup is a separate image file, named with the Screen ID; its supplied dimensions are recorded above.
- [x] The numbered images exist, and their numbers match the # column of the element inventory (modal-only elements are identified separately).
- [x] Every visible element in the mockups appears in the element inventory.
- [ ] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Navigation targets use the current Screen List IDs.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and the view / reschedule / cancel / dispatch-lock actions of AD-UC-04 are covered by interaction rows.
