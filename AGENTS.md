# Angular Input Demo

- Hier nur projektweite Regeln. Entscheidungen, Begründungen und Messungen in `README.md` oder Projektdoku, offene Punkte in `Agents.todo.md`, Erledigtes in die Git-Historie.
- Verzeichnisregeln in die dortige `AGENTS.md` (beim Lesen einer Datei geladen).
- Pläne unter `docs/plans/` beginnen mit `**Status:** Plan | In Arbeit | Done | Empfehlung, nicht implementiert`.

## Entwicklung und Prüfung

- Angular 22 + Material: In `src/app/multi-select-chips/` übernimmt `FormFieldMultiSelectBase<T>` die Integration mit `ControlValueAccessor` und `MatFormFieldControl`. In `MultiSelectChips` nur spezifische Hooks implementieren.
- Tailwind v4: PostCSS und `src/styles.scss`; Utilities in den Templates verwenden.
- `pnpm start` für `ng serve`, `pnpm test` für Vitest (`*.spec.ts` neben der Komponente), `pnpm build` für `ng build`.
- GitHub Pages wie in `.github/workflows/deploy.yml` bauen: `pnpm exec ng build --configuration production --base-href /angular-input-demo/`.
- Vor jedem Commit und in CI: `ratchet check` (Preset `agent-rules`).
