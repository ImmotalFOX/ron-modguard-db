# Как добавить новый мод в базу RoN-ModGuard

1. Привяжите нужный мод в **RoN-ModGuard** через кнопку **`ID`**.
2. Нажмите **Экспорт базы ID** (файл сохранится в `%AppData%\RoNModGuard\ron_modguard_mappings_v1.json`).
3. Добавьте **только новые** проверенные записи (`unit_key`, `mod_id`, `nexus_name`, `nexus_url`) в `ron_modguard_mappings_v1.json` и откройте Pull Request.
4. GitHub Actions автоматически проверит JSON на корректность, отсутствие дублей, локальных путей и ключей.

Запрещено загружать: `nexus_key.dpapi`, `settings.json`, `mod_metadata_cache.dat`, `matcher_weights.json`.
