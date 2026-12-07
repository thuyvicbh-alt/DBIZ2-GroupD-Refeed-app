# Screen Spec: S-F01-04 My pickup requests

| Field | Value |
|---|---|
| Screen ID | S-F01-04 |
| Screen name | My pickup requests |
| Actor | Supplier |
| Priority | Must in Screen List · Should for FR-01-15 in W4 |
| Feature | F-01 Supplier Onboarding & Pickup Management |
| Activity diagrams | [AD-UC-04](../../activity/AD-UC-04.md) and [SD-UC-04](../../use-case/SD-UC-04.md) for request selection. [AD-UC-03](../../activity/AD-UC-03.md) for the creation result from S-F01-03. |
| Mockup images | `img/S-F01-04-default.png` (default), `img/S-F01-04-default-numbered.png`, four state images and four numbered state images (section 2) |
| Frame width | 370px screen inside a 390 × 844 device frame (team convention). The five supplied exports are 1680 × 3120 pixels, including the surrounding margin and state caption. |
| Figma frame | ReFeed APP: supplied exports captioned "S-F01-04 · Trạng thái 1/5" to "S-F01-04 · Trạng thái 5/5"; the five supplied images are the visual reference for this spec |
| Status | Draft · W0/W1 reviewed at [3fead6e](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/tree/3fead6e707f5e4c01d313834b66c3c262fb095eb) |

## 1. Purpose

Navigation follows the [Screen List](../screen-list.md) and [Screen Transition](../screen-transition.md#1-supplier). The screen is marked Must in the catalogue. Implementation priority for live request status and rules is Should in [W4](../../function-list/w4-priorities.md) (FR-01-15).

**Shown when:** the supplier opens their pickup requests from the open-requests shortcut on S-F00-02 or selects “Xem yêu cầu của tôi” on S-F01-03 after creating a request.

**The user leaves this screen when:** they select a request to open S-F01-05, tap "Đặt lịch thu gom" to open S-F01-03, or select another area in the bottom navigation. S-F01-05 handles rescheduling and cancellation for eligible Requested pickups under [W0 BR-03](../../function-list/w0-scope.md#business-rules).

## 2. Mockup

![S-F01-04](img/S-F01-04-default.png)

**Numbered:** each number is the # of the element inventory in section 3. Element 15 (Empty message) appears only in Empty, element 16 (Loading placeholders) only in Loading, element 17 (Load error and recovery) only in Error, and element 18 (Creation confirmation) only in Success. Element 11 (Last status update) is visible in Error and Success, but is absent from the supplied Default image. Elements 6–12 are numbered on the first request card where present. The Success list continues below the fixed footer and can be scrolled. Numbers and leaders are documentation annotations added to copies of the supplied images; the caption below the phone is not product UI.

| Default, numbered | Empty, numbered | Loading, numbered | Error, numbered | Success, numbered |
|---|---|---|---|---|
| ![S-F01-04 default numbered](img/S-F01-04-default-numbered.png) | ![S-F01-04 empty numbered](img/S-F01-04-empty-numbered.png) | ![S-F01-04 loading numbered](img/S-F01-04-loading-numbered.png) | ![S-F01-04 error numbered](img/S-F01-04-error-numbered.png) | ![S-F01-04 success numbered](img/S-F01-04-success-numbered.png) |

| State | Image |
|---|---|
| Default | [`img/S-F01-04-default.png`](img/S-F01-04-default.png) |
| Empty | [`img/S-F01-04-empty.png`](img/S-F01-04-empty.png) |
| Loading | [`img/S-F01-04-loading.png`](img/S-F01-04-loading.png) |
| Error | [`img/S-F01-04-error.png`](img/S-F01-04-error.png) (refresh failed; cached requests remain visible) |
| Success | [`img/S-F01-04-success.png`](img/S-F01-04-success.png) (a newly created request is confirmed above the list) |

Colours, fonts and corners follow the design tokens in
[ui-conventions.md](../ui-conventions.md#6-design-tokens). The five state images show Trang chủ selected. The expected section is Thu gom. This spec uses Ví của tôi, the label on the current Supplier home and wallet. The shared UI conventions still use Tích lũy.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
|---|---|---|---|---|---|
| 1 | Status bar | Device chrome | static mockup time "10:31", three dots and the small vertical battery indicator | Yes | none; device chrome, not pickup data |
| 2 | Title | Header | static: "Yêu cầu thu gom" | Yes | none; no Back button or avatar |
| 3 | Context line | Text | `supplier.business_name` · `supplier.id`; example "Quán Phở Hàng Bài · SUP-00125" | Yes | `SUP-` + 5 digits |
| 4 | Status filters | Segmented control | "Tất cả" with `pickup_list.total_count` when known; "Đang xử lý"; "Đã xong" | Yes | one selected; processing = Requested, Driver Assigned, Arrived; done = Completed, Cancelled; omit the count while initially loading |
| 5 | List heading | Text | "Yêu cầu của bạn · " + `pickup_list.filtered_count` | No | shown in Default and Success; count is scoped to the signed-in supplier and current filter |
| 6 | Request list and cards | Scrollable list / tappable card | own `pickup` records, newest `created_at` first | No | one card per request; the whole card opens the selected request |
| 7 | Request ID | Text | `pickup.id`; example "PK-00125" | No | `PK-` + 5 digits |
| 8 | Status badge | Badge | `pickup.status`: "Đã gửi yêu cầu", "Đã phân tài xế", "Đã đến", "Hoàn tất", "Đã hủy" | No | text + icon + colour; the supplied list illustrates Requested, Completed and Cancelled |
| 9 | Pickup appointment | Text | `pickup.scheduled_date` · `pickup.time_window` | No | `dd/MM/yyyy · HH:mm–HH:mm` |
| 10 | Origin and estimate | Text | `pickup.location.address` · `pickup.estimated_volume_min/max` | No | whole-kg range, e.g. "12 Hàng Bài, Hoàn Kiếm · 30 - 50 kg"; address wraps |
| 11 | Last status update | Text | "Cập nhật " + `pickup.last_status_update_at` | No | `HH:mm · dd/MM/yyyy`; shown in the supplied Error and Success cards; not shown in Default |
| 12 | Xem chi tiết yêu cầu | Card action with arrow | static label | No | same destination as the card: S-F01-05; no direct cancel or reschedule action |
| 13 | Đặt lịch thu gom | Primary button | static label | Yes | opens S-F01-03; remains available in all five states |
| 14 | Bottom navigation | Navigation | static: "Trang chủ" · "Thu gom" · "Ví của tôi" · "Xanh" · "Hồ sơ" | Yes | supplied images highlight Trang chủ; expected active tab for this screen is Thu gom (open question 1); targets at least 44 × 56px |
| 15 | Empty message | Card | document icon; "Chưa có yêu cầu nào" — "Đặt lịch thu gom để ReFeed sắp xếp chuyến đầu tiên của bạn." | No | shown after a successful zero-result query; keep #13 available |
| 16 | Loading placeholders | Skeleton cards with text | three placeholder cards; "Đang tải yêu cầu…" | No | no real IDs, statuses or count until loaded; placeholders are not tappable |
| 17 | Load error and recovery | Banner, retry button and cache timestamp | "Chưa tải được yêu cầu" — "Kiểm tra kết nối rồi tải lại danh sách."; "Tải lại danh sách"; "Dữ liệu lúc " + `pickup_list.fetched_at` | No | keep cached data when available; timestamp uses `HH:mm · dd/MM/yyyy`; retry the current filter |
| 18 | Creation confirmation | Success banner | check icon; "Đã tạo yêu cầu thu gom"; `pickup.id` · `pickup.status` | No | shown only after server-confirmed creation on S-F01-03; does not imply driver assignment |

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Header "Yêu cầu thu gom", "Quán Phở Hàng Bài · SUP-00125"; filter "Tất cả (3)" selected; heading "Yêu cầu của bạn · 3". Three cards: PK-00125, "Đã gửi yêu cầu", 25/09/2026 · 08:00–10:00, 30 - 50 kg; PK-00118, "Hoàn tất", 18/09/2026 · 08:00–10:00, 20 - 30 kg; PK-00109, "Đã hủy", 11/09/2026 · 08:00–10:00, 20 - 30 kg. Each uses address "12 Hàng Bài, Hoàn Kiếm" and action "Xem chi tiết yêu cầu". No last-update rows are shown. Fixed "Đặt lịch thu gom" and bottom navigation; Trang chủ is highlighted in the supplied image (section 9). | Own request list loaded successfully with records |
| Empty (no data) | Same header; "Tất cả (0)" selected. Document-icon card "Chưa có yêu cầu nào" — "Đặt lịch thu gom để ReFeed sắp xếp chuyến đầu tiên của bạn." No list heading or request cards. "Đặt lịch thu gom" and bottom navigation remain. | Successful query returns no requests for this supplier and the selected filter |
| Loading | Same header and filters; "Tất cả" has no count. Text "Đang tải yêu cầu…" and three grey skeleton cards replace the request list; no badges or real request values. "Đặt lịch thu gom" and bottom navigation remain. Skeletons are non-interactive and the current filter remains selected while fetching. | Initial fetch, filter change or retry is in progress |
| Error | Show “Chưa tải được yêu cầu”, “Tải lại danh sách” and the current filter. If a scoped cache exists, render its cards and fetch time. With no cache, omit cards, counts and cache time. The supplied image shows PK-00125 and PK-00118 alongside a displayed count of 3. See §9 for this data discrepancy. Creation and navigation remain available. | Initial load or refresh fails |
| Success / confirmation | Green check banner "Đã tạo yêu cầu thu gom" — "PK-00125 · Đã gửi yêu cầu". "Tất cả (3)", heading "Yêu cầu của bạn · 3" and the three request cards remain; PK-00125 is first. Cards show last-update rows: PK-00125 at 10:12 · 24/09/2026, PK-00118 at 09:42 · 18/09/2026, PK-00109 at 15:20 · 10/09/2026. The third card continues below the fixed footer, so the list scrolls. "Đặt lịch thu gom" and bottom navigation remain. | The supplier returns from S-F01-03 after request creation is confirmed |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
|---|---|---|---|---|
| 1 | Status filters | tap | Selects the requested group and reloads only the supplier's requests; shows Loading, then the result or Error | stays |
| 2 | Request card / Xem chi tiết yêu cầu | tap | Opens the selected request. S-F01-05 checks ownership and loads the current status and BR-03 modification eligibility (FR-01-15). A cached list badge does not authorize a change. | S-F01-05 |
| 3 | Đặt lịch thu gom | tap | Opens the pickup request form; profile eligibility is checked there | S-F01-03 |
| 4 | Tải lại danh sách | tap (error state) | Retries the current filter; replaces cached data and clears the error after a successful response | stays (loading, then default or empty) |
| 5 | Request list | scroll | Reveals the remaining cards while the header, creation button and bottom navigation remain fixed | stays |
| 6 | Trang chủ | tap | Opens the supplier home | S-F00-02 |
| 7 | Thu gom | tap | Keeps the active collection section on the request list. The separate booking button opens the form. | stays |
| 8 | Ví của tôi | tap | Opens the supplier's loyalty and payout balance | S-F05-01 |
| 9 | Xanh | tap | Opens the supplier's Green Profile | S-F05-02 |
| 10 | Hồ sơ | tap | Opens Supplier account. The Point-of-Origin profile is available from that screen. | S-F01-06 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Scope request cards, filter counts and cached data to the authenticated supplier. Check role permission separately. | FR-01-15 for selected detail, FR-06-04 for permission, screen rule for supplier ownership |
| SR-002 | Every card opens S-F01-05. Modification eligibility is evaluated from the current detail response under BR-03, so stale Requested cards may open a locked request. | BR-03; Screen List; Screen Transition, Supplier |
| SR-003 | Appointment, estimate, status and last-update values are read-only here. Opening a card fetches status and validation rules for the selected request on S-F01-05. | FR-01-15, SD-UC-04 |
| SR-004 | Filter groups use the existing pickup status catalogue. Within a group, requests are shown newest first by creation time. | ui-conventions §3; list ordering convention |
| SR-005 | Empty requires a successful query. Show Error for a failed fetch and label any retained data with its fetch time. | ui-conventions §4, list state design |
| SR-006 | Show the creation banner after S-F01-03 confirms the new Requested pickup and returns its ID. Driver Assigned is set after dispatch and triggers the BR-03 lock on detail. | FR-01-13, FR-01-14, FR-02-06, BR-03, Screen Transition |
| SR-007 | Counts and cached cards describe the same supplier and filter result. Omit counts that cannot be verified from the available result. | List state design, open question 3 |
| SR-008 | Badges and messages use text and icon as well as colour. IDs, dates and estimated quantities follow the shared formats. | ui-conventions §§2, 3, 5 |
| SR-009 | Mark Thu gom as the active section. Follow the current supplier navigation destinations in §5. | Screen Transition, S-F00-02, S-F05-01 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-01-15 | Selecting an owned pickup opens its status and applicable modification rules on S-F01-05. |
| FR-01-13 | Receives the saved Requested pickup when returning from the creation form on S-F01-03. |
| FR-01-14 | Uses the returned pickup ID in the confirmed creation banner. |
| FR-02-06 | Reflects Driver Assigned when current list data is returned after confirmed dispatch. |
| FR-06-04 | Checks supplier role permission. SR-001 specifies record and cache ownership. |

The screen design specifies list queries, filters and caching. FR-01-15 in W1 specifically covers status and rules for a selected request.

## 8. Responsive and accessibility notes

- Smallest supported width: 360px; addresses and status labels wrap without obscuring the request ID or card action.
- Designed on a 370 × 824 screen inside a 390 × 844 device frame; the request list scrolls above the fixed creation button and bottom navigation. The supplied full-article exports are 1680 × 3120 pixels, so they are not the 1470 × 2832 cropped exports of the reference spec.
- Touch targets at least 44 × 44px: the whole request card is tappable, filters have full-height targets, the primary button is 52px high and each bottom-nav item is at least 44 × 56px.
- Status badges use text and icon; announce loading, errors and successful creation to screen readers. Skeletons are decorative and non-interactive; the clock and battery are device chrome.
- Body text contrast at least 4.5:1. The active tab must use the correct current-area label and selected state, not colour alone; the supplied active-tab mismatch is an open question.

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: all five supplied S-F01-04 images highlight Trang chủ instead of Thu gom. Should the active tab be corrected?] | No for this draft; yes for final navigation styling | Open. Preserve the supplied images; expected implementation highlights Thu gom, following ui-conventions §3. |
| 2 | Which wallet label is used? | No | Use Ví của tôi → S-F05-01 per the current supplier home and wallet. The shared conventions still use Tích lũy. |
| 3 | [NEEDS CLARIFICATION: Error shows Tất cả (3) but only PK-00125 and PK-00118 appear in the cached list. Is the cache partial or is the count stale?] | No for this draft; yes for count/cache behaviour | Open. Do not assume an unseen third record; final count and cards must use the same result scope. |
| 4 | Which screen is Supplier home? | No | Closed by Screen List and Transition. Trang chủ opens S-F00-02. |
| 5 | [NEEDS CLARIFICATION: Default omits per-request update times while Error and Success include them. Should update times be visible in every loaded state?] | No | Open. This spec documents the supplied state images exactly; confirm a consistent loaded-card layout with the group. |
| 6 | [NEEDS CLARIFICATION: how long does the inline creation-confirmation banner remain visible?] | No | Open. Do not infer the toast's four-second timeout for this inline banner; clear it when the user leaves or explicitly refreshes the list until another duration is agreed. |
| 7 | [NEEDS CLARIFICATION: should a long request history use pagination or load more on scroll?] | No for the five-state draft | Open. Keep the current filter and creation order; the API pagination contract is not specified by the supplied images. |

---

## Completion checklist

- [x] The mockup is a separate image file, named with the Screen ID; its supplied dimensions are recorded above.
- [x] The numbered images exist, and their numbers match the # column of the element inventory.
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Navigation targets use the current Screen List IDs.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and the request-selection/status-view actions of AD-UC-04 served by this screen are covered by interaction rows for this screen. Tracking/ETA is covered in S-F01-05.
