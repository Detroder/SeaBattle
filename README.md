```mermaid
flowchart TB
    %% Клиенты
    C["Android-клиенты<br/>Игрок 1 / Игрок 2"]

    %% Основные сервисы
    GW["API Gateway<br/>Порт :8080"]
    MM["Matchmaking Service<br/>Порт :8081"]
    GE["Game Engine<br/>Порт :8082"]
    PR["Profile Service<br/>Порт :8083"]

    %% Хранилища и инфраструктура
    RD[("Redis<br/>Порт :6379")]
    PG[("PostgreSQL<br/>Порт :5432")]
    KF[["Kafka<br/>Порт :9092"]]
    LC["Log Collector<br/>Порт :5044"]

    %% Синхронные соединения
    C -->|"HTTPS / WSS :443"| GW
    GW -->|"HTTP POST /find"| MM
    MM -->|"Запись игрока в очередь"| RD
    GE -->|"Запрос состояния игрового поля"| RD
    PR -->|"SQL SELECT / UPDATE"| PG

    %% Постоянное WebSocket-соединение
    GW ==>|"WebSocket: X, Y / HIT / MISS"| GE

    %% Асинхронные события
    GE -.->|"MATCH_FINISHED"| KF
    KF -.->|"Получение события"| PR

    %% Сбор логов
    GW -.->|"Логи + Trace-ID"| LC
    MM -.->|"Логи + Trace-ID"| LC
    GE -.->|"Логи + Trace-ID"| LC
    PR -.->|"Логи + Trace-ID"| LC

    %% Цветовое оформление
    classDef client fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef gateway fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef service fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
    classDef database fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:2px
    classDef monitoring fill:#FCE7F3,stroke:#DB2777,color:#831843,stroke-width:2px

    class C client
    class GW gateway
    class MM,GE,PR service
    class RD,PG,KF database
    class LC monitoring
```
