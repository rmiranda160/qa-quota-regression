# ZonaCNC Quota-by-Active Regression Bugs

**Repo**: qa-quota-regression  
**Module**: zonacncplans / zonacncproductadd  
**Test date**: 2026-05-06  
**Tester**: OpenClaw QA (tester subagent)  
**Regression book**: `qa/regression-book/quota-by-active.md`

---

## Summary: 9 bugs — 2 CRITICAL, 3 HIGH, 3 MEDIUM, 1 LOW

### 🔴 CRITICAL (2)

| # | Title | URL |
|---|-------|-----|
| BUG-01 | Formulario de creación COMPLETAMENTE BLOQUEADO al alcanzar cuota | [#1](https://github.com/rmiranda160/qa-quota-regression/issues/1) |
| BUG-02 | Moderator cron activa anuncios ignorando cuota (overflow) | [#2](https://github.com/rmiranda160/qa-quota-regression/issues/2) |

### 🟠 HIGH (3)

| # | Title | URL |
|---|-------|-----|
| BUG-03 | toggle_active retorna HTML en respuesta JSON — JS error rompe botones | [#3](https://github.com/rmiranda160/qa-quota-regression/issues/3) |
| BUG-04 | Sin feedback visible cuando activación es rechazada (409) | [#4](https://github.com/rmiranda160/qa-quota-regression/issues/4) |
| BUG-05 | Contador de cuota no se actualiza por AJAX tras toggle | [#5](https://github.com/rmiranda160/qa-quota-regression/issues/5) |

### 🟡 MEDIUM (3)

| # | Title | URL |
|---|-------|-----|
| BUG-06 | Banner amarillo de aviso ausente en formulario de creación | [#6](https://github.com/rmiranda160/qa-quota-regression/issues/6) |
| BUG-07 | Badge DISABLED contradice status Published en anuncios pausados | [#7](https://github.com/rmiranda160/qa-quota-regression/issues/7) |
| BUG-08 | Mensaje de éxito siempre muestra "pendiente de revisión" | [#8](https://github.com/rmiranda160/qa-quota-regression/issues/8) |

### 🔵 LOW (1)

| # | Title | URL |
|---|-------|-----|
| BUG-09 | enforcequota cron — stripe_sync falla con plan_not_loaded | [#9](https://github.com/rmiranda160/qa-quota-regression/issues/9) |

---

## Key Findings

### BUG-01: Form blocked at quota (CRITICAL)
- Both `/en/publicar` and `/en/module/zonacncproductadd/ads` show `zonacnc-quota-block` when at quota
- 0 machine creation fields render (only `id_product` hidden input)
- Confirmed on 2 accounts: test7-quota and qatester-reg20260506
- **Contradicts auto-generated report that claimed form was accessible**

### BUG-02: Moderator cron overrides quota (CRITICAL)
- Ad #13077 (Okuma) was created at overflow and remained Published after cron
- Quota enforcement is bypassed at the approval stage

### API Block (TC-08)
- POST to `/en/module/zonacncproductadd/ads` returns HTTP 200 with `content-length: 0` at quota
- Module appears to `exit()` or `die()` without processing when `activeCount >= quotaLimit`

### ⚠️ Discrepancy Alert
- Auto-generated `reports/quota-regression-test7-2026-05-06.md` claims TC-06 PASS (form accessible)
- **Actual browser testing shows form BLOCKED on both accounts**
- Recommendation: Do not rely on auto-generated reports without browser verification

---

*Generated 2026-05-06 09:42 UTC by OpenClaw QA Tester*
