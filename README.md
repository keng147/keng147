### Открытые инструменты для учёта, МСБ и разработки

Собираю небольшие локальные утилиты на Python 3.10+ с обёртками `SKILL.md` (подходят для Claude Code, Codex, Cursor, GigaCode, GigaCowork и запуска из обычной консоли).

В расчётных задачах использую `Decimal`, поддержку `CP1251`/`UTF-8-sig` и проверку контрольных разрядов по правилам ФНС, ЦБ РФ и GS1. Скрипты работают локально с файлами выгрузок и ничего не отправляют наружу.

#### Репозиторий: [keng147/agent-skills](https://github.com/keng147/agent-skills) (MIT) | Зеркало: [GitVerse](https://gitverse.ru/Nvd147/agent-skills)

**Учёт и налоги**
- [upd-bank-reconcile](https://github.com/keng147/agent-skills/tree/master/upd-bank-reconcile): сверка счетов, актов и УПД с банковской выпиской
- [usn-nds-2026-optimizer](https://github.com/keng147/agent-skills/tree/master/usn-nds-2026-optimizer): расчёт порогов и ставок УСН + НДС по КУДиР
- [fns-ens-reconcile](https://github.com/keng147/agent-skills/tree/master/fns-ens-reconcile): сверка справки ФНС по ЕНС с данными 1С
- [ru-payroll-ndfl-audit](https://github.com/keng147/agent-skills/tree/master/ru-payroll-ndfl-audit): проверка НДФЛ (13–22%) и взносов МСП в ведомостях
- [ru-counterparty-rekvizity-audit](https://github.com/keng147/agent-skills/tree/master/ru-counterparty-rekvizity-audit): проверка контрольных сумм ИНН, ОГРН, БИК, р/с и к/с

**Маркетплейсы, реклама, закупки**
- [china-batch-landed-cost](https://github.com/keng147/agent-skills/tree/master/china-batch-landed-cost): расчёт партионной себестоимости из Китая (курс на дату оплаты, комиссия перевода, карго, таможня, брак) -> свежий `sku_cogs.csv`
- [wb-ozon-unit-profit](https://github.com/keng147/agent-skills/tree/master/wb-ozon-unit-profit): чистая прибыль по отчётам реализации WB и Ozon (с контролем неполного COGS)
- [wb-ozon-sku-rescue](https://github.com/keng147/agent-skills/tree/master/wb-ozon-sku-rescue): симулятор спасения убыточных SKU WB/Ozon (цена безубыточности, порог выкупа, потолок ДРР)
- [yandex-direct-waste-audit](https://github.com/keng147/agent-skills/tree/master/yandex-direct-waste-audit): поиск неэффективного расхода, проверка UTM и минус-слова в Директе
- [avito-autoload-feed-audit](https://github.com/keng147/agent-skills/tree/master/avito-autoload-feed-audit): проверка XML/XLSX-фидов Авито Автозагрузки до публикации
- [fz44-bid-margin-audit](https://github.com/keng147/agent-skills/tree/master/fz44-bid-margin-audit): расчёт рентабельности заявки и порога антидемпинга по 44-ФЗ

**Стройка и маркировка**
- [smeta-lsr-audit](https://github.com/keng147/agent-skills/tree/master/smeta-lsr-audit): проверка арифметики локальных смет и сверка с КС-2
- [chestny-znak-kiz-audit](https://github.com/keng147/agent-skills/tree/master/chestny-znak-kiz-audit): проверка DataMatrix (КИЗ) и сверка сканов ТСД с XML УПД

**Разработка и эксплуатация**
- [onec-bsl-audit](https://github.com/keng147/agent-skills/tree/master/onec-bsl-audit): статическая проверка модулей 1С (`.bsl`, `.os`)
- [sql-query-plan-audit](https://github.com/keng147/agent-skills/tree/master/sql-query-plan-audit): разбор `EXPLAIN ANALYZE` PostgreSQL и частых ошибок в SQL
- [nginx-incident-log-audit](https://github.com/keng147/agent-skills/tree/master/nginx-incident-log-audit): разбор `access.log` Nginx (5xx, p95/p99, сканеры)

Баги и примеры нестандартных выгрузок (без реальных ПДн) можно оставлять в [Issues](https://github.com/keng147/agent-skills/issues).
