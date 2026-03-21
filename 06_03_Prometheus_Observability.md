# 06_03: Prometheus Observability (Metrics & Alerting)

## 🎯 Мета (Objective)
Зафіксувати архітектуру моніторингу та спостереження (Observability) для екосистеми Gaia 2.0. Документ описує збір технічних та бізнес-метрик через Prometheus, візуалізацію в Grafana та систему раннього попередження про збої в 12 блокчейн-мережах та IoT-інфраструктурі.

## ✅ Статус (Status)
* **Поточний TRL:** TRL 7 (Гем `prometheus-client` інтегровано, кастомні лічильники в сервісах активовані, ендпоінт `/metrics` захищений шаром безпеки).
* **Пов'язані модулі:** Логічне ядро — `04_02_Business_Logic`, Децентралізований деплой — `06_02_Akash_Network_Integration`.

## 🛑 Блокери (Blockers / Needs Action)
* **High Cardinality:** При масштабуванні до мільйонів дерев додавання `tree_did` як лейбла до метрик призведе до вибуху пам'яті Prometheus. **Суворе правило:** ідентифікатори об'єктів (ID) заборонено використовувати в лейблах. Використовувати тільки категорії (network, error_type, token_type).

---

## 🛠️ 1. Архітектурне Рішення: Lean Prometheus

Ми відмовилися від важких обгорток (Yabeda) та складних стандартів (OpenTelemetry) на користь прямої інтеграції через `prometheus-client`.

**Переваги:**
* **Lean:** Один гем, нуль транзитивних залежностей.
* **Thread-safe:** Критично для 26 Sidekiq воркерів, що працюють паралельно.
* **Custom Metrics:** Ми інструментуємо лише те, що має значення для бізнесу та фінансів.

---

## 📊 2. Реєстр Ключових Метрик (Metric Registry)

### А. Лічильники (Counters — накопичувальні)
Ці метрики тільки зростають і дозволяють обчислювати швидкість (rate) подій.

| Метрика | Лейбли | Де викликається | Бізнес-сенс |
|---|---|---|---|
| `scc_minted_total` | `token_type` | `BlockchainMintingService` | Обсяг успішної емісії SCC/SFC. |
| `scc_slashed_total` | — | `BlockchainBurningService` | Обсяг примусово спалених активів. |
| `rpc_errors_total` | `network`, `type` | `ApplicationWeb3Worker` | Стан зв'язку з 12 блокчейнами. |
| `telemetry_processed_total`| — | `TelemetryUnpackerService`| Інтенсивність "дихання" лісу. |
| `telemetry_fraud_total` | — | `TelemetryUnpackerService`| Кількість відхилених атак (spoofing). |

### Б. Датчики (Gauges — миттєві значення)
Оновлюються в момент збору даних Prometheus (scrape).

| Метрика | Лейбли | Джерело | Що відстежує |
|---|---|---|---|
| `web3_queue_size` | `queue` | `PrometheusCollector` | Кількість транзакцій у черзі Sidekiq. |
| `web3_queue_latency` | `queue` | `PrometheusCollector` | Затримка виконання блокчейн-операцій. |

---

## 🔐 3. Протокол Безпеки Ендпоінту (Endpoint Shield)

Оскільки метрики містять чутливі фінансові дані, доступ до `/metrics` суворо обмежений через `PrometheusCollector` middleware.

**Шари захисту:**
1. **IP Allowlist:** Дозволено лише localhost (127.0.0.1) та внутрішні підмережі (RFC 1918). Зовнішні запити отримують 403 Forbidden.
2. **HTTP Basic Auth:** Вимагає `PROMETHEUS_AUTH_USER` та `PASSWORD`, якщо вони встановлені в ENV.
3. **Custom CIDR:** Підтримка змінної `PROMETHEUS_ALLOWED_IPS` для динамічного білого списку в Akash/GCP.

---

## 🚨 4. Матриця Реагування (Alerting Rules)

Ми використовуємо Grafana Alerting для перетворення аномалій у метриках на сповіщення в PagerDuty/Telegram.

| Сценарій | Поріг (Threshold) | Дія |
|---|---|---|
| **RPC Blackout** | `rate(rpc_errors_total[5m]) > 10` | Термінова перевірка ключів Alchemy/Infura. |
| **Minting Stall** | `web3_queue_size > 500` | Масштабування кількості воркерів у Kamal/Akash. |
| **Mass Slashing** | `scc_slashed_total > 1000` | Перевірка кластерів на наявність пожежі або системного збою. |
| **Forest Silence** | `rate(telemetry_processed_total[1h]) == 0` | Перевірка магістрального каналу Starlink. |

---

## 📂 5. Карта Файлів (Implementation Map)

* **`Gemfile`**: Додано `prometheus-client`.
* **`config/initializers/prometheus.rb`**: Реєстрація всіх метрик у глобальному модулі `SilkenNet::Metrics`.
* **`app/middleware/prometheus_collector.rb`**: Rack-шар для безпеки та збору миттєвих значень Sidekiq.
* **`config/application.rb`**: Підключення middleware у стек Rails.