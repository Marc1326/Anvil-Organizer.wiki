# QA Report: Instanz-Wechsel Bug

**Datum:** 2026-02-19
**Severity:** CRITICAL
**Status:** Bug gefunden

## Zusammenfassung

Der Instanz-Wechsel funktioniert nicht mehr nach dem Filter-Fix. 4 parallele QA-Prüfer haben die Ursache identifiziert.

## Root Cause

**Fehlender Parameter bei `_load_filter_state()` Aufruf in `_apply_bg3_instance()`**

| Zeile | Code | Status |
|-------|------|--------|
| 968 | `def _load_filter_state(self, instance_path: Path)` | Signatur |
| 796 | `self._load_filter_state(instance_path)` | KORREKT |
| 2656 | `self._load_filter_state()` | **BUG** |

### Fehler

```
TypeError: _load_filter_state() missing 1 required positional argument: 'instance_path'
```

Dieser Fehler tritt bei JEDEM Versuch auf, eine BG3-Instanz zu laden.

## Fix

**Datei:** `anvil/mainwindow.py`
**Zeile:** 2656

```diff
- self._load_filter_state()
+ self._load_filter_state(instance_path)
```

Die Variable `instance_path` ist bereits in Zeile 2620 definiert:
```python
instance_path = self._current_instance_path
```

## Weitere Findings

### SubAgent 2: _save_filter_state() + closeEvent

- **Status:** SICHER
- None-Check vorhanden (Zeile 954)
- OSError wird abgefangen (Zeile 963-966)
- Kein Crash möglich

### SubAgent 3: Exception-Stellen ohne try/except

| Zeile | Code | Severity |
|-------|------|----------|
| 805 | `profiles_dir.iterdir()` | MEDIUM |
| 338 (instance_manager.py) | `f.write_text()` | MEDIUM |

Diese sind nicht der aktuelle Blocker, sollten aber später abgesichert werden.

## Aufwand

- **Fix:** 1 Zeile ändern
- **Risiko:** Sehr niedrig
- **Test:** BG3-Instanz wechseln und prüfen ob Filter geladen werden
