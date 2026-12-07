# Screen Spec: S-F00-02 Supplier home

| Field             | Value |
| ----------------- | ----- |
| Screen ID         | S-F00-02 |
| Screen name       | Supplier home |
| Actor             | Supplier |
| Priority          | Must |
| Feature           | F-00 Navigation & Home |
| Activity diagrams | None: main entry screen after login for Supplier; routes to the pickup request, signing, balance and receipt screens |
| Mockup images     | `img/S-F00-02-default.png` (default), `img/S-F00-02-default-numbered.png`, four state images and four numbered state images (section 2) |
| Frame width       | 370px screen inside a 390 × 844 device frame, exported at 3x; state images are 1410 × 2772 pixels, numbered images are 1470 × 2832 pixels (30px transparent padding so that the number badges have room) |
| Figma frame       | Frames "S-F00-02 / 1" to "S-F00-02 / 5", page "Trang chủ NCC & Kho · 5 trạng thái" in the ReFeed Figma file (not re-checked against the images in this version) |
| Status            | Draft |

## 1. Purpose

**Shown when:** the supplier logs in successfully, taps the "Trang chủ" tab, or returns to home after signing a transaction.

**The user leaves this screen when:** they tap the notifications icon, tap "Ký giao dịch" on the pending transaction banner, tap "Đặt lịch thu gom" to book a collection, tap "Xem biên nhận" on the success banner, tap one of the four summary cards, or tap another tab of the bottom bar.

## 2. Mockup

[![S-F00-02](img/S-F00-02-default.png)](img/S-F00-02-default.png)

**Numbered:** each number is the # of the element inventory in section 3. An element keeps the same number in every state.

| State | Numbers shown on the image |
| ----- | -------------------------- |
| Default | 1–13 |
| Empty | 1–6, 8, 13, 15 |
| Loading | 1–4, 5, 8, 9–12 (on the skeleton blocks), 13, 16 |
| Error | 1–6, 8–14 |
| Success | 1–6, 8–14 |

In the Loading image, the number on a grey block names the element the block holds the place of; the block shows no data and cannot be tapped. The block for element 5 also covers the tier pill (6). The pending transaction banner (7) has no block.

| Default, numbered | Empty, numbered | Loading, numbered | Error, numbered | Success, numbered |
| --- | --- | --- | --- | --- |
| [![S-F00-02 default numbered](img/S-F00-02-default-numbered.png)](img/S-F00-02-default-numbered.png) | [![S-F00-02 empty numbered](img/S-F00-02-empty-numbered.png)](img/S-F00-02-empty-numbered.png) | [![S-F00-02 loading numbered](img/S-F00-02-loading-numbered.png)](img/S-F00-02-loading-numbered.png) | [![S-F00-02 error numbered](img/S-F00-02-error-numbered.png)](img/S-F00-02-error-numbered.png) | [![S-F00-02 success numbered](img/S-F00-02-success-numbered.png)](img/S-F00-02-success-numbered.png) |

| State   | Image |
| ------- | ----- |
| Default | [`img/S-F00-02-default.png`](img/S-F00-02-default.png) (has a transaction awaiting signature, COL-00891) |
| Empty   | [`img/S-F00-02-empty.png`](img/S-F00-02-empty.png) (new supplier, no collection yet) |
| Loading | [`img/S-F00-02-loading.png`](img/S-F00-02-loading.png) |
| Error   | [`img/S-F00-02-error.png`](img/S-F00-02-error.png) (network lost, showing cached data from 09:12) |
| Success | [`img/S-F00-02-success.png`](img/S-F00-02-success.png) (COL-00891 signed and UC-12 credit confirmed) |

The Success export shows confirmed credit. The signed variant with an unconfirmed balance update is described in section 4.

Colours, fonts and corners follow the design tokens in [ui-conventions.md](../ui-conventions.md#6-design-tokens).

## 3. Element inventory

Data field names are proposed; align them with the data dictionary.

| #  | Element | Type | Content / data source | Required | Validation |
| -- | ------- | ---- | --------------------- | -------- | ---------- |
| 1  | Supplier avatar | Badge | initials of `supplier.business_name` (example: "PH") | Yes | 2 letters |
| 2  | Notifications | Icon button | static bell icon; red count `notification.unread_count` on the top-right corner only when greater than 0 (example: 1) | Yes | none |
| 3  | Business name | Header | `supplier.business_name` (example: "Quán Phở Hàng Bài") | Yes | |
| 4  | Context line | Text | `supplier.id` · `supplier.address` (example: "SUP-00125 · 12 Hàng Bài, Hoàn Kiếm") | Yes | `SUP-` + 5 digits |
| 5  | Balance card | Metric card (primary) | label "SỐ DƯ TÍCH LŨY"; `wallet.balance` (example: "262.650 đ") | Yes | integer >= 0; `.` as thousands separator + " đ" |
| 6  | Tier pill | Pill | "Hạng " + `loyalty.tier` + " · " + `loyalty.verified_weight` + " kg đã xác thực" (example: "Hạng 1 · 25,5 kg đã xác thực") | Yes | tier is a whole number; weight with 1 decimal and decimal comma |
| 7  | Pending transaction banner | Warning banner | clock icon; title `pending.count` + " giao dịch chờ bạn ký"; body `collection.id` + " · " + `collection.actual_quantity` + " kg · " + `collection.amount` + " đ"; link "Ký giao dịch" | No | shown while at least one transaction awaits the signature |
| 8  | Đặt lịch thu gom | Primary button | static label | Yes | none; not tappable while loading |
| 9  | Open requests card | Summary card | icon + label "Yêu cầu đang mở"; `pickup_request.open_count` + " yêu cầu"; subtext `pickup_request.id` (example: "1 yêu cầu", "PK-00131"); chevron | No | integer >= 0; hidden in the empty state |
| 10 | Next collection card | Summary card | icon + label "Lần thu gom tới"; `next_collection.date`; subtext `next_collection.time_from` + " – " + `next_collection.time_to` (example: "27/09/2026", "08:00 – 10:00"); chevron | No | `dd/MM/yyyy`; `HH:mm`; hidden in the empty state |
| 11 | UCO delivered card | Summary card | icon + label "UCO đã giao"; `uco.delivered_weight` + " kg"; subtext `uco.collection_count` + " lần thu gom" (example: "25,5 kg", "1 lần thu gom"); chevron | No | 1 decimal + " kg"; integer count; hidden in the empty state |
| 12 | Latest receipt card | Summary card | icon + label "Biên nhận gần nhất"; `receipt.amount` + " đ"; subtext `collection.id` (example: "262.650 đ", "COL-00836"); chevron | No | `COL-` + 5 digits; hidden in the empty state |
| 13 | Bottom navigation | Tab bar | tabs "Trang chủ" (active, bold, green), "Thu gom", "Ví của tôi", "Xanh", "Hồ sơ" | Yes | each tab at least 44 × 56 px |
| 14 | Status banner | Warning banner (error) / success banner (confirmed signing) | error: triangle icon, "Không tải được số liệu mới nhất", "Mất kết nối mạng. Đang hiển thị dữ liệu lúc " + `cache.last_synced_at` + ".", link "Thử lại"; confirmed signing: check icon, "Đã ký giao dịch " + `collection.id`, link "Xem biên nhận". Body: show "Chưa xác nhận được cập nhật số dư" until UC-12 confirms credit, then show the confirmed amount as "+[amount] đ đã được cộng vào số dư tích lũy." | No | error: when the fetch fails, time as `HH:mm`; success: after the signing result is confirmed |
| 15 | Empty collection card | Empty state card | truck icon; "Bạn chưa có lần thu gom nào"; "Đặt lịch thu gom đầu tiên để bắt đầu tích lũy. Số dư và hạng thành viên tăng sau mỗi lần thu gom bạn ký xác nhận." | No | shown only when the supplier has no collection yet |
| 16 | Loading text | Text | static: "Đang tải trang chủ..." | No | shown only in the loading state |

## 4. States

| State | What the user sees | Trigger |
| ----- | ------------------ | ------- |
| Default | Time 9:41. Header "PH", "Quán Phở Hàng Bài", "SUP-00125 · 12 Hàng Bài, Hoàn Kiếm", bell with red count "1"; balance card "262.650 đ" with pill "Hạng 1 · 25.5 kg đã xác thực"; amber banner "1 giao dịch chờ bạn ký", "COL-00891 · 32,5 kg · 334.750 đ", link "Ký giao dịch"; button "Đặt lịch thu gom"; four cards ("1 yêu cầu · PK-00131", "27/09/2026 · 08:00 – 10:00", "25.5 kg · 1 lần thu gom", "262.650 đ · COL-00836"); bottom bar with "Trang chủ" active. | Screen opened with data and at least one transaction awaiting the supplier's signature |
| Empty (no data) | Header without bell count; balance card "0 đ" with pill "Hạng 1 · 0 kg đã xác thực"; button "Đặt lịch thu gom"; white card with truck icon "Bạn chưa có lần thu gom nào" and its explanation in place of the four cards; no banner; bottom bar stays. | The supplier has no collection yet |
| Loading | Header (1–4, bell without count) and bottom bar (13) visible. Six grey skeleton blocks in the loaded layout: one large (balance card 5), one full-width (button 8), four in a 2 × 2 grid (cards 9–12). Below them, centred text "Đang tải trang chủ..." (16). No banner, no figures. | Initial screen load, or "Thử lại" tapped, while fetching the home data |
| Error | Amber banner at the top: triangle icon, "Không tải được số liệu mới nhất", "Mất kết nối mạng. Đang hiển thị dữ liệu lúc 09:12.", link "Thử lại"; balance card "262.650 đ" with pill "Hạng 1 · 25,5 kg đã xác thực", button and four cards ("25,5 kg · 1 lần thu gom", "262.650 đ · COL-00836") show the last cached data; bell keeps count "1". The screen shows banner 14 only (see open question 2). | Network connection lost or API timeout when fetching the home data |
| Success / confirmation | Green banner "Đã ký giao dịch COL-00891" with "Xem biên nhận". Remove COL-00891 from the transactions awaiting signature and show its signed receipt in "Biên nhận gần nhất". While UC-12 credit is unconfirmed, show "Chưa xác nhận được cập nhật số dư" and keep the last confirmed balance, verified weight and tier. After UC-12 confirms credit, show "+334.750 đ đã được cộng vào số dư tích lũy." and the returned balance "597.400 đ" and tier "Hạng 2 · 58 kg đã xác thực". The credited mockup also shows "UCO đã giao" as "58 kg · 2 lần thu gom". | Returned to home after signing is confirmed. The balance message depends on the UC-12 result. |

**Sample data check:** balance 262.650 + 334.750 = 597.400 đ; verified weight 25,5 + 32,5 = 58,0 kg; collections 1 + 1 = 2.

## 5. Interactions and navigation

Target Screen IDs come from the Screen List and the Screen Transition diagram; screen names follow the spec files.

| #  | Element | User action | System response | Goes to screen |
| -- | ------- | ----------- | --------------- | -------------- |
| 1  | Notifications (2) | tap | Opens the notifications for the supplier | S-F03-01 (default until a notifications screen is defined; see open question 8) |
| 2  | "Ký giao dịch" in banner 7 | tap | Opens the signing screen for the pending transaction `COL-00891` | S-F03-01 |
| 3  | Đặt lịch thu gom (8) | tap | Opens the pickup request form | S-F01-03 |
| 4  | Open requests card (9) | tap | Opens the open pickup request(s) | S-F01-04 |
| 5  | Next collection card (10) | tap | Opens the upcoming collection | S-F01-05 |
| 6  | UCO delivered card (11) | tap | Opens the supplier's Green Profile | S-F05-02 |
| 7  | Latest receipt card (12) | tap | Opens the receipt shown on the card (`COL-00836` before signing, `COL-00891` after) | S-F03-02 |
| 8  | Tab "Trang chủ" (13) | tap | Nothing; already active | stays |
| 9  | Tabs "Thu gom", "Ví của tôi", "Xanh", "Hồ sơ" (13) | tap | Switches to the selected area | "Thu gom" S-F01-03; "Ví của tôi" S-F05-01; "Xanh" S-F05-02; "Hồ sơ" S-F01-06 (Screen List; see open question 6) |
| 10 | "Thử lại" in banner 14 (error) | tap | Re-fetches the home data | stays (loading, then default/empty or error state) |
| 11 | "Xem biên nhận" in banner 14 (success) | tap | Opens the receipt of the signed transaction `COL-00891` | S-F03-02 |
| 12 | Avatar (1), balance card (5), tier pill (6) | tap | Display only; the avatar opens the supplier account | stays; avatar: S-F01-06 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| ------- | ---- | ------ |
| SR-001 | The supplier only sees balance, tier, requests, collections and receipts that belong to their own `supplier.id`. | FR-06-04 |
| SR-002 | Display the last confirmed balance, verified weight and tier returned by UC-12. Update those values from the confirmed UC-12 result. | FR-05-03, FR-05-04, FR-05-05 |
| SR-003 | Remove a transaction from banner 7 once signing is confirmed. Banner 14 confirms the signature and keeps the receipt available while credit is checked. Show the credited amount only after UC-12 confirms it. | [AD-UC-08](../../activity/AD-UC-08.md), [SD-UC-08](../../use-case/SD-UC-08.md), BR-08 |
| SR-004 | In the Empty state, "Đặt lịch thu gom" stays active so the first booking can be made from home. Profile completeness is checked on submit (S-F01-03). | Screen design; FR-01-09 |
| SR-005 | If fetching fresh data fails, the app shows the last cached data with its sync time (`HH:mm`) in the error banner; it never replaces real figures with zeros. | Offline resilience convention |
| SR-006 | While loading, skeleton blocks keep the layout of the loaded screen, show one line of loading text, and cannot be tapped. | ui-conventions §3 (Skeleton) |
| SR-007 | All status banners (warning, error, success) use an icon + bold title + descriptive text, never colour alone. | ui-conventions §5 |

## 7. Linked requirements

FR IDs and names follow the [W1 Function List](../../function-list/w1-function-list.md).

| FR ID | What this screen does for it |
| ----- | ---------------------------- |
| FR-01-04 | Is the dashboard shown after a new supplier account is created (returning suppliers: see AD-UC-01 open question 2) |
| FR-05-01 | Shows the supplier's loyalty tier and accumulated payout balance (progress to the next tier is shown on S-F05-01, not here) |
| FR-06-04 | Opens only for a role that has the supplier permission |

**Related functions, entry only** (carried out on the target screen): FR-01-11 (pickup form, S-F01-03), FR-01-15 (existing pickup request, S-F01-04 / S-F01-05), FR-03-01 (draft awaiting signature, S-F03-01), FR-03-11 (receipt, S-F03-02), FR-05-07 (Green Profile, S-F05-02). The figures on cards 9 to 12 use the proposed data fields in section 3.

## 8. Responsive and accessibility notes

- Designed on a 370 × 824 screen inside a 390 × 844 device frame; smallest supported width 360 px; the four summary cards stay in a 2-column grid with equal width and a small gap; values and subtexts do not truncate.
- Vertical scroll is enabled when banners are shown above the balance card; the bottom bar stays fixed.
- Touch targets at least 44 × 44 (ui-conventions §5): bell button, "Đặt lịch thu gom" button, each summary card and each tab; inline links ("Ký giao dịch", "Thử lại", "Xem biên nhận") need extra vertical padding to reach a 44px hit area.
- Banners use different icons alongside the text: clock (pending), triangle (error), check mark (success); text contrast at least 4.5:1 (ui-conventions §5).

## 9. Open questions

| # | Question | Blocking? | Status |
| - | -------- | --------- | ------ |
| 1 | [NEEDS CLARIFICATION: When two or more transactions await the supplier's signature, how should banner 7 present them?] | No | Open. Default: Shows the count and the oldest transaction; the link goes to that transaction. |
| 2 | [NEEDS CLARIFICATION: In the Error state, which banners should the supplier see while cached data is displayed?] | No | Open. Default: Banner 14 only, as in the mockup. |
| 3 | [NEEDS CLARIFICATION: How long should the green success banner stay on screen?] | No | Open. Default: Remains until the next screen refresh or navigation action. |
| 4 | [NEEDS CLARIFICATION: How should cards 9 to 12 present a supplier who has collections but no open request, no upcoming collection, or no verified UCO volume?] | No | Open. Default: The card stays and shows "Chưa có" as its value. |
| 5 | [NEEDS CLARIFICATION: Should the screen support pull-to-refresh, like the warehouse home (S-F00-03)?] | No | Open. Default: Yes; pulling down re-fetches the data and shows the Loading state. |
| 6 | [NEEDS CLARIFICATION: Which screen should the tab "Thu gom" open: the pickup request form (S-F01-03) or the request list (S-F01-04)?] | No | Open. Default: S-F01-03, as in the Screen List. |
| 7 | [NEEDS CLARIFICATION: Should signing a transaction mark the related notification as read and update the bell count?] | No | Open. Default: Yes; signing clears the related notification. |
| 8 | [NEEDS CLARIFICATION: Which screen should the bell open once a notifications screen is defined?] | No | Open. Default: The bell opens the transaction awaiting signature (S-F03-01). |
| 9 | [NEEDS CLARIFICATION: How should the home screen reflect the tier upgrade bonus (FR-05-06) when the supplier reaches a new tier?] | No | Open. Default: The screen shows the balance returned by the system. |

---

## Completion checklist

- [x] The mockup is a separate cropped image file, named with the Screen ID, at the frame width (`img/S-F00-02-<state>.png`).
- [x] The numbered images exist for all five states, and their numbers match the # column of the element inventory.
- [x] Every visible element in the mockup appears in the element inventory.
- [x] The design tokens in ui-conventions.md are referenced as the standard for colours, fonts and corners.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every interaction in section 5 states its destination or that the user stays on the screen.
- [x] Every element that displays data names the field it displays (proposed names).
- [x] Every linked FR exists in the Function List; the screen has no activity diagram, so every action is covered by an interaction row in section 5.
