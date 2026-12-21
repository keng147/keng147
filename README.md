### Открытые инструменты для учёта, МСБ и разработки (47 навыков)

Собираю небольшие локальные утилиты на Python 3.10+ с обёртками `SKILL.md` (подходят для Claude Code, Codex, Cursor, GigaCode, GigaCowork и запуска из обычной консоли).

В расчётных задачах использую `Decimal`, поддержку `CP1251`/`UTF-8-sig` и проверку контрольных разрядов по правилам ФНС, ЦБ РФ и GS1. Скрипты работают локально с файлами выгрузок и ничего не отправляют наружу.

#### Репозиторий: [keng147/agent-skills](https://github.com/keng147/agent-skills) (MIT) | Зеркало: [GitVerse](https://gitverse.ru/Nvd147/agent-skills)

**Продажи, реклама, найм и Битрикс24**
- [yandex-direct-waste-audit](https://github.com/keng147/agent-skills/tree/master/yandex-direct-waste-audit): поиск неэффективного расхода, проверка UTM и минус-слова в Яндекс Директе
- [yandex-direct-rsya-placements-audit](https://github.com/keng147/agent-skills/tree/master/yandex-direct-rsya-placements-audit): аудит мусорных площадок РСЯ и генерация готового блок-листа
- [avito-autoload-feed-audit](https://github.com/keng147/agent-skills/tree/master/avito-autoload-feed-audit): проверка XML/CSV/XLSX-фидов Авито Автозагрузки до публикации
- [avito-pro-ads-cpl-audit](https://github.com/keng147/agent-skills/tree/master/avito-pro-ads-cpl-audit): аудит эффективности объявлений Авито Pro (CPL, стоимость контакта, слив платных услуг продвижения)
- [erir-ord-erid-ad-audit](https://github.com/keng147/agent-skills/tree/master/erir-ord-erid-ad-audit): аудит маркировки рекламы ЕРИР/ОРД (`erid`), разаллокаций актов и 3% сбора (ст. 18.2 38-ФЗ)
- [hh-recruitment-audit](https://github.com/keng147/agent-skills/tree/master/hh-recruitment-audit): прескрининг откликов hh.ru и Авито Работы до открытия платных контактов, честный стаж, антидубль с CRM и CPH
- [b24-rest-app-code-audit](https://github.com/keng147/agent-skills/tree/master/b24-rest-app-code-audit): аудит кода REST-приложений и вебхуков Битрикс24 (лимит 2 req/sec, batch, утечки секретов, пагинация)
- [b24-amo-crm-export-audit](https://github.com/keng147/agent-skills/tree/master/b24-amo-crm-export-audit): очистка выгрузок сделок и лидов Битрикс24 и amoCRM (телефоны, дубли, зависшие сделки, UTM)
- [b24-telephony-missed-calls-audit](https://github.com/keng147/agent-skills/tree/master/b24-telephony-missed-calls-audit): аудит пропущенных звонков АТС и Битрикс24, SLA перезвона и потерь выручки

**ИБ, 152-ФЗ, ФСТЭК, ГОСТ TLS и Реестр ПО**
- [rkn-152fz-site-audit](https://github.com/keng147/agent-skills/tree/master/rkn-152fz-site-audit): статический аудит сайтов и фронтенда на нарушения 152-ФЗ и ст. 13.11 КоАП
- [152fz-mobile-sdk-privacy-audit](https://github.com/keng147/agent-skills/tree/master/152fz-mobile-sdk-privacy-audit): аудит мобильных приложений Android/iOS/Flutter на зарубежные SDK и 152-ФЗ перед RuStore
- [ru-pii-secrets-log-audit](https://github.com/keng147/agent-skills/tree/master/ru-pii-secrets-log-audit): сканер утечек российских ПДн (ИНН, СНИЛС, паспорта, карты МИР) и секретов в коде и логах
- [ru-csv-152fz-anonymizer](https://github.com/keng147/agent-skills/tree/master/ru-csv-152fz-anonymizer): табличное обезличивание ПДн (`CSV/TSV/XLSX/JSON`) по Приказу РКН № 140
- [reestr-po-license-audit](https://github.com/keng147/agent-skills/tree/master/reestr-po-license-audit): аудит лицензий зависимостей и генерация SBOM CycloneDX 1.5 под Реестр ПО Минцифры
- [fstek-rbpo-21-audit](https://github.com/keng147/agent-skills/tree/master/fstek-rbpo-21-audit): статический аудит репозитория по ГОСТ Р 56939-2024 (РБПО) и Приказу ФСТЭК № 21
- [ru-crypto-gost-tls-audit](https://github.com/keng147/agent-skills/tree/master/ru-crypto-gost-tls-audit): аудит TLS-конфигов и X.509 сертификатов ГОСТ Р 34.10-2012 / НУЦ Минцифры

**Финансы, налоги, кадры и бухгалтерия РФ**
- [upd-bank-reconcile](https://github.com/keng147/agent-skills/tree/master/upd-bank-reconcile): сверка счетов, актов и УПД с банковской выпиской
- [usn-nds-2026-optimizer](https://github.com/keng147/agent-skills/tree/master/usn-nds-2026-optimizer): расчёт порогов и ставок УСН + НДС по КУДиР
- [fns-ens-reconcile](https://github.com/keng147/agent-skills/tree/master/fns-ens-reconcile): сверка справки ФНС по ЕНС с данными 1С
- [1c-osv-60-62-debt-audit](https://github.com/keng147/agent-skills/tree/master/1c-osv-60-62-debt-audit): аудит ОСВ 60, 62 и 76.АВ из 1С (незачтённые авансы, НДС и 3-летний срок давности)
- [ru-payroll-ndfl-audit](https://github.com/keng147/agent-skills/tree/master/ru-payroll-ndfl-audit): проверка НДФЛ (13-22%) и взносов МСП в ведомостях
- [hr-tabel-t13-overtime-audit](https://github.com/keng147/agent-skills/tree/master/hr-tabel-t13-overtime-audit): аудит табелей Т-13 и СКУД (лимиты сверхурочных ст. 99 ТК РФ и доплаты)
- [ru-counterparty-rekvizity-audit](https://github.com/keng147/agent-skills/tree/master/ru-counterparty-rekvizity-audit): проверка контрольных сумм ИНН, ОГРН, БИК, р/с и к/с
- [self-employed-npd-risk-audit](https://github.com/keng147/agent-skills/tree/master/self-employed-npd-risk-audit): аудит выплат самозанятым (НПД) на риски переквалификации ФНС
- [clientbank-115fz-risk-audit](https://github.com/keng147/agent-skills/tree/master/clientbank-115fz-risk-audit): самоаудит банковских выписок по критериям 115-ФЗ, 18-МР и ЗСК ЦБ РФ
- [ru-lease-lizing-schedule-audit](https://github.com/keng147/agent-skills/tree/master/ru-lease-lizing-schedule-audit): расчёт эффективной ставки `XIRR`, налогового щита и рисков графика лизинга

**Маркетплейсы, логистика, склад и закупки РФ**
- [china-batch-landed-cost](https://github.com/keng147/agent-skills/tree/master/china-batch-landed-cost): расчёт партионной себестоимости из Китая (курс на дату оплаты, комиссия перевода, карго, таможня, брак) -> свежий `sku_cogs.csv`
- [wb-ozon-unit-profit](https://github.com/keng147/agent-skills/tree/master/wb-ozon-unit-profit): чистая прибыль по отчётам реализации WB и Ozon (с контролем неполного COGS)
- [wb-ozon-sku-rescue](https://github.com/keng147/agent-skills/tree/master/wb-ozon-sku-rescue): симулятор спасения убыточных SKU WB/Ozon (цена безубыточности, порог выкупа, потолок ДРР)
- [wb-ozon-ovh-acceptance-audit](https://github.com/keng147/agent-skills/tree/master/wb-ozon-ovh-acceptance-audit): аудит штрафов габаритов ОВХ и актов расхождений приёмки WB и Ozon
- [moysklad-1c-stock-reconcile](https://github.com/keng147/agent-skills/tree/master/moysklad-1c-stock-reconcile): сверка складских остатков и ОСВ 41 МойСклад и 1С (пересорт, кратность, дубли)
- [courier-route-delivery-cost-audit](https://github.com/keng147/agent-skills/tree/master/courier-route-delivery-cost-audit): сверка реестров наложенного платежа СДЭК, Boxberry и Почты РФ с заказами CRM
- [fz44-bid-margin-audit](https://github.com/keng147/agent-skills/tree/master/fz44-bid-margin-audit): расчёт рентабельности заявки и порога антидемпинга по 44-ФЗ

**Строительство, автопарк и маркировка**
- [smeta-lsr-audit](https://github.com/keng147/agent-skills/tree/master/smeta-lsr-audit): проверка арифметики локальных смет и сверка с КС-2
- [ru-fuel-cards-waybill-audit](https://github.com/keng147/agent-skills/tree/master/ru-fuel-cards-waybill-audit): аудит транзакций топливных карт и путевых листов автопарка
- [chestny-znak-kiz-audit](https://github.com/keng147/agent-skills/tree/master/chestny-znak-kiz-audit): проверка DataMatrix (КИЗ) и сверка сканов ТСД с XML УПД

**1С, платежи, базы данных, облака и DevOps РФ**
- [ru-sbp-yukassa-tbank-webhook-audit](https://github.com/keng147/agent-skills/tree/master/ru-sbp-yukassa-tbank-webhook-audit): аудит вебхуков ЮKassa, Т-Банк, СБП и чеков 54-ФЗ
- [onec-bsl-audit](https://github.com/keng147/agent-skills/tree/master/onec-bsl-audit): статическая проверка модулей 1С (`.bsl`, `.os`)
- [onec-edt-migration-audit](https://github.com/keng147/agent-skills/tree/master/onec-edt-migration-audit): предмиграционный аудит проектов 1С:EDT и XML-конфигураций
- [onec-exchange-plan-xml-audit](https://github.com/keng147/agent-skills/tree/master/onec-exchange-plan-xml-audit): потоковый аудит XML-обмена 1С `EnterpriseData` и правил КД2
- [onec-roles-rls-audit](https://github.com/keng147/agent-skills/tree/master/onec-roles-rls-audit): аудит прав ролей (`Rights.xml`) и RLS-ограничений конфигураций 1С
- [pg-1c-tuning-audit](https://github.com/keng147/agent-skills/tree/master/pg-1c-tuning-audit): аудит настроек PostgreSQL / Postgres Pro и блокировок под 1С
- [clickhouse-schema-query-audit](https://github.com/keng147/agent-skills/tree/master/clickhouse-schema-query-audit): аудит DDL-схем `MergeTree`, партиций и тяжёлых запросов ClickHouse
- [ru-docker-import-substitution-audit](https://github.com/keng147/agent-skills/tree/master/ru-docker-import-substitution-audit): аудит Dockerfile, docker-compose и Helm под импортозамещение и реестры РФ
- [ru-cloud-terraform-audit](https://github.com/keng147/agent-skills/tree/master/ru-cloud-terraform-audit): аудит Terraform (`.tf`) для Yandex Cloud, VK Cloud и Cloud.ru
- [sql-query-plan-audit](https://github.com/keng147/agent-skills/tree/master/sql-query-plan-audit): разбор `EXPLAIN ANALYZE` PostgreSQL и частых ошибок в SQL
- [nginx-incident-log-audit](https://github.com/keng147/agent-skills/tree/master/nginx-incident-log-audit): разбор `access.log` Nginx (5xx, p95/p99, сканеры)

Баги и примеры нестандартных выгрузок (без реальных ПДн) можно оставлять в [Issues](https://github.com/keng147/agent-skills/issues).
