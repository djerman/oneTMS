# LOGISTIK Platform UI Theme — `theme.md`

Овај документ дефинише унификовани визуелни идентитет LOGISTIK платформе, који покрива све три апликације:

- **oneWMS** (Vaadin UI инспирисан NetBeans RCP изгледом)
- **oneTMS** (модерни SaaS UI)
- **Prati** (tracking dashboard UI)

Циљ theme система је:

1. Уједначен изглед платформе.
2. Под-теме (subthemes) омогућавају специфичност по сервису.
3. Cursor AI и тимови за развој добијају доследну UI основу.
4. Лако проширив, флексибилан дизайн систем.

---

# 1. Основни визуелни принципи

LOGISTIK платформа следи три кључна правила:

### ✔ Rule 1: Јединствена палета боја за све апликације  
### ✔ Rule 2: Две под-теме (WMS Retro / TMS Modern)  
### ✔ Rule 3: Идентичан layout framework (AppLayout + Sidebar + Content)

---

# 2. Палета боја (shared palette)

Ово су master боје које користе све апликације:

| Name | Hex | Description |
|------|------|-------------|
| `--l-primary` | `#005FB8` | главна бренд боја |
| `--l-primary-light` | `#E3F0FF` | светли акценти |
| `--l-secondary` | `#0A2540` | тамна навигација / текст |
| `--l-accent` | `#2ECC71` | статуси, успеси |
| `--l-danger` | `#E74C3C` | грешке |
| `--l-warning` | `#F1C40F` | упозорења |
| `--l-info` | `#3498DB` | информативни елементи |
| `--l-bg` | `#F7F9FB` | глобална позадина |
| `--l-surface` | `#FFFFFF` | панели, картице |
| `--l-border` | `#DCE2EB` | контуре, линије |

Ове боје чине основ LOGISTIK система.

---

# 3. Типографија

## FONT FAMILY
```
font-family: "Inter", "Roboto", "Segoe UI", sans-serif;
```

## Хијерархија заглавља
| Коришћење | CSS променљива | Величина |
|-----------|----------------|----------|
| h1 | --l-h1 | 26px, bold |
| h2 | --l-h2 | 22px, semi-bold |
| h3 | --l-h3 | 18px, medium |
| section-title | --l-section | 14px, bold |
| table-header | --l-table | 13px, semi-bold |
| body | --l-body | 14px |

Vaadin theme променљиве ће ово одмах применити на све компоненте.

---

# 4. Layout систем

Све UI апликације користе исту основу:

### ✔ AppLayout (header + sidebar + content)
### ✔ Максимална ширина садржаја: 1400px
### ✔ Grid spacing: 12px
### ✔ Component spacing: 8px
### ✔ Section spacing: 24px

Example:
```
:root {
  --l-gap-xs: 4px;
  --l-gap-sm: 8px;
  --l-gap-md: 12px;
  --l-gap-lg: 24px;
}
```

---

# 5. Shared Vaadin компоненте

LOGISTIK theme долази са прилагођеним компонентама:

### ✔ Button (primary/secondary/ghost)  
### ✔ Card (панел са сенком)  
### ✔ FormField (стандардизовани размак + label позиција)  
### ✔ DataGrid (једнообразни header, селекција, линије)  
### ✔ StatusPill (мала боја + статус текст)  
### ✔ Toolbar (за master-detail context actions)  

Ово ће Cursor AI користити за генерисање целог UI-а.

---

# 6. Под-тема 1: `logistik-wms-theme` (RCP-inspired)

oneWMS треба да визуелно подсећа на myWMS NetBeans RCP клијент.

Под-тема укључује:

### ✔ Тамнија navigation bar боја: `#0A2540`  
### ✔ Углате компоненте (border-radius: 2px)  
### ✔ Подељени панели (SplitLayout као default container)  
### ✔ Thick borders (RCP стил)  
### ✔ Toolbar испод header-а са контекстуалним акцијама  
### ✔ Tree navigation (лево)  
### ✔ „Workbench“ изглед екрана

Ово чини да се корисници који познају стари myWMS одмах осећају „као код куће“.

---

# 7. Под-тема 2: `logistik-modern-theme` (TMS/Prati)

oneTMS и Prati користе модерни SaaS UI:

### ✔ Rounded components (border-radius: 6–8px)  
### ✔ Light UI + cards  
### ✔ Table-first layout with filters  
### ✔ Modern sidebar  
### ✔ Responsive card view за мобилне уређаје  
### ✔ Tag/Chip компоненте за статусе  
### ✔ Timeline компоненте за праћење  

Ова под-тема ће бити основа за професионални TMS UI.

---

# 8. Status colors (GLOBAL)

Сви статуси у систему су визуелно уједначени:

| Статус | Боја | Пример коришћења |
|--------|-------|-------------------|
| CREATED | `#BDC3C7` | нови налог |
| PLANNED | `#3498DB` | планирана рута |
| DISPATCHED | `#9B59B6` | возач кренуо |
| IN_TRANSIT | `#F1C40F` | у транзиту |
| DELIVERED | `#2ECC71` | успешно испоручено |
| CANCELLED | `#E74C3C` | отказано |

Ово ће Cursor користити за компоненцију TransportOrderView и Timeline.

---

# 9. Iconography (ВАЖНО)

Све апликације користе:

### ✔ Vaadin Icons  
### ✔ Исто map icon set (за Prati + TMS)
### ✔ Custom icons for logistics (optionally added later)

---

# 10. Mode: Light + Optional Dark

LOGISTIK theme користи:

- default light mode  
- опциони dark mode (касније можемо укључити)

---

# 11. Коначни резултат

LOGISTIK UI theme омогућава:

### ✔ унификован SaaS изглед за TMS и Prati  
### ✔ RCP-инспирисан WMS UI који задржава познату функционалност  
### ✔ јединствен UX који повезује сва три система  
### ✔ висок степен аутоматизације у Cursor AI коду  

Ово је темељ за све наредне фазе.

