# Контракты API
## 1. Описание значимости артефакта
| Раздел | Содержание |
| :-------------|:-------------|
| Процесс и контекст использования      |При разработке межкомпонентного взаимодействия     |
| Цель создания    | Описание контрактов для взаимодействия компонентов Системы    |
| Что становится определено      | Определены методы, адреса и параметры для осуществления взаимодействия компонентов Системы, логика обработки ошибок     |
| Пользователи артефакта    | Аналитики, разработчики, тестировщики   |
| Использование в дальнейшем  | Тестирование Системы    |
| Последствия отсутствия     | Разработка неверного взаимодействия компонентов системы, отсутствие обработки ошибок.      |
## 2. Назначение документа
Документ содержит описание API-Контрактов для выполнения операций c накопительным счетом, таких как: открытие счета, пополнение, списание баланса и прочее. Описание выполнено в формате OpenAPI спецификации.

## 3. OpenAPI
```
openapi: 3.0.3
info:
  title: Savings Account API
  description: |
    API работы с накопительными счетами.
  version: 1.0.0

servers:
  - url: https://api.bank.example/v1
security:
  - bearerAuth: []


paths:
  /products:
    get:
      summary: Список доступных продуктов накопительных счетов
      description: |
        Возвращает справочник продуктов, доступных для открытия: ставка,
        валюта, основа начисления процентов, минимальная сумма пополнения
        и минимальный неснижаемый остаток. Используется веб-приложением
        для экрана выбора продукта перед открытием счёта.
      responses:
        '200':
          description: Список продуктов
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'

  /products/{productId}:
    get:
      summary: Данные продукта накопительного счёта
      parameters:
        - name: productId
          in: path
          required: true
          description: Идентификатор продукта из справочника products
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: Данные продукта
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          description: Продукт не найден или недоступен для отображения
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /savings-accounts:
    get:
      summary: Список накопительных счетов клиента
      description: |
        Возвращает счета текущего клиента. Если среди счетов есть записи в
        статусе OPENING, сервис выполняет восстановление по чтению: повторяет
        вызов АБС с тем же внутренним идентификатором счёта. Если счёт открыт
        в АБС — доисполняет открытие (статус ACTIVE, событие уведомления);
        если АБС отвечает, что счёт не создавался — удаляет запись как
        несостоявшуюся попытку; если АБС недоступна — счёт остаётся в OPENING
        и отображается со статусом «Открывается».
      responses:
        '200':
          description: Список счетов клиента (возможно, пустой)
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/SavingsAccount'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '503':
          $ref: '#/components/responses/ServiceUnavailable'

    post:
      summary: Открытие накопительного счёта
      description: |
        Создаёт счёт с нулевым остатком (первоначальный взнос не требуется).
        На счёт фиксируется ставка продукта на момент открытия; впоследствии
        она может изменяться при изменении ставки продукта. Синхронно вызывает
        АБС; при успешном ответе счёт переводится в статус ACTIVE, публикуется
        событие ACCOUNT_OPENED. Требует идемпотентности: повторный запрос
        с тем же X-Idempotency-Key не создаёт второй счёт.
      parameters:
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OpenSavingsAccountRequest'
            example:
              productId: 42
      responses:
        '201':
          description: Счёт открыт
          headers:
            Location:
              description: URL созданного счёта
              schema:
                type: string
                format: uri-reference
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SavingsAccount'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '503':
          description: |
            АБС недоступна (таймаут или ошибка соединения). Счёт остаётся
            в статусе OPENING; повторный запрос с тем же ключом
            идемпотентности возобновляет открытие.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /savings-accounts/{accountId}:
    get:
      summary: Данные накопительного счёта
      parameters:
        - $ref: '#/components/parameters/AccountId'
      responses:
        '200':
          description: Данные счёта
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SavingsAccount'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '503':
          $ref: '#/components/responses/ServiceUnavailable'

  /savings-accounts/{accountId}/closure:
    post:
      summary: Закрытие накопительного счёта
      description: |
        Переводит счёт в статус CLOSED. Неснижаемый остаток продукта
        действует, пока счёт открыт: при закрытии ограничение снимается,
        и остаток счёта выводится целиком — переводится на счёт клиента
        в рамках операции закрытия (финальная выплата).
        Финальная выплата состоит из двух операций: зачисление всех
        рассчитанных, но не выплаченных процентов (INTEREST; при основе
        MIN_BALANCE предварительно выполняется доначисление за неполный
        период — от дня, следующего за последней выплатой, до даты
        закрытия включительно) и вывод остатка счёта (WITHDRAWAL).
        Синхронно вызывает АБС: закрытие счёта проводится и на стороне
        АБС, номер счёта сохраняется, публикуется событие ACCOUNT_CLOSED.
        Повторный запрос по счёту, который уже закрыт или закрывается,
        возвращает его актуальное состояние (200), вызов АБС не повторяется.
        При таймауте АБС счёт остаётся в статусе ACTIVE; повторный запрос
        возобновляет закрытие для того же счёта — идемпотентность на стороне
        АБС (по идентификатору счёта) предотвращает дублирование.
      parameters:
        - $ref: '#/components/parameters/AccountId'
      responses:
        '200':
          description: Счёт закрыт (или уже был закрыт ранее)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SavingsAccount'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          description: |
            Закрытие невозможно: счёт находится в статусе, не допускающем
            закрытия (OPENING, BLOCKED).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '503':
          description: |
            АБС недоступна (таймаут или ошибка соединения). Статус счёта
            не изменяется; повторный запрос возобновляет закрытие.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /savings-accounts/{accountId}/operations:
    get:
      summary: История операций по счёту
      parameters:
        - $ref: '#/components/parameters/AccountId'
        - name: type
          in: query
          required: false
          description: |
            Фильтр по типу операции. Если не указан — возвращаются операции
            всех типов. Смена значения фильтра сбрасывает курсор пагинации:
            повторный запрос начинается с первой страницы.
          schema:
            $ref: '#/components/schemas/OperationType'
        - name: limit
          in: query
          required: false
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 20
        - name: cursor
          in: query
          required: false
          description: Курсор постраничной выборки (идентификатор последней операции предыдущей страницы)
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: Список операций
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OperationList'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'

    post:
      summary: Создание операции по счёту (пополнение или списание)
      description: |
        Создаёт операцию пополнения или списания и проводит её через АБС.
        Требует идемпотентности: повторный запрос с тем же X-Idempotency-Key
        возвращает результат исходной операции, дубликат не создаётся.
      parameters:
        - $ref: '#/components/parameters/AccountId'
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOperationRequest'
            example:
              type: DEPOSIT
              amount: 15000.00
              description: Пополнение с карты
      responses:
        '201':
          description: Операция проведена
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Operation'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          description: |
            Недостаточно средств для списания; списание нарушило бы
            минимальный неснижаемый остаток продукта; либо счёт находится
            в статусе, не допускающем операций.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '503':
          $ref: '#/components/responses/ServiceUnavailable'

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    IdempotencyKey:
      name: X-Idempotency-Key
      in: header
      required: true
      description: |
        Ключ идемпотентности. Генерируется клиентом (UUID v4), сохраняется
        до получения итогового ответа и повторно отправляется при повторе
        запроса. Ключи с истёкшим сроком (рекомендуется 24 часа) могут
        обрабатываться как новые запросы.
      schema:
        type: string
        format: uuid
        example: 550e8400-e29b-41d4-a716-446655440000
    AccountId:
      name: accountId
      in: path
      required: true
      description: Внутренний идентификатор счёта
      schema:
        type: integer
        format: int64

  responses:
    BadRequest:
      description: |
        Некорректный запрос: продукт не найден или отключён из продажи,
        параметры не прошли валидацию.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Unauthorized:
      description: Нет действующей сессии или токена
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Forbidden:
      description: Доступ к операции запрещён
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    NotFound:
      description: Ресурс не найден
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    ServiceUnavailable:
      description: АБС недоступна (таймаут или ошибка соединения)
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'

  schemas:
    Product:
      type: object
      properties:
        id:
          type: integer
          format: int64
          description: Идентификатор продукта (products.id)
        name:
          type: string
          description: Название продукта
          example: Накопительный счёт «Копилка»
        currency:
          type: string
          description: Валюта счёта, ISO 4217
          example: RUB
        interestRate:
          type: number
          format: decimal
          description: |
            Текущая (базовая) ставка продукта, % годовых. Применяется
            к вновь открываемым счетам и — с даты вступления изменений —
            к действующим счетам данного продукта.
          example: 16.00
        accrualBasis:
          type: string
          description: |
            Основа начисления процентов:
            DAILY_BALANCE — проценты рассчитываются ежедневно, по остатку
            счёта на конец каждого дня периода;
            MIN_BALANCE — проценты рассчитываются за период по минимальному
            остатку на счёте в течение периода.
            Выплата начисленных процентов в обоих случаях производится
            на счёт ежемесячно, в первый рабочий день следующего месяца.
            При закрытии счёта до конца периода расчёт выполняется
            за фактическое число дней от последней выплаты до даты закрытия.
          enum: [DAILY_BALANCE, MIN_BALANCE]
          example: DAILY_BALANCE
        minBalance:
          type: number
          format: decimal
          description: |
            Минимальный неснижаемый остаток, ниже которого не может опуститься
            баланс счёта (0 — ограничений нет).
          example: 1000.00
        minTopUpAmount:
          type: number
          format: decimal
          description: Минимальная сумма пополнения
          example: 100.00

    AccountStatus:
      type: string
      description: |
        Статус счёта. OPENING — переходное состояние между созданием записи
        и подтверждением открытия от АБС.
      enum: [OPENING, ACTIVE, BLOCKED, CLOSED]

    OpenSavingsAccountRequest:
      type: object
      required: [productId]
      properties:
        productId:
          type: integer
          format: int64
          description: Идентификатор продукта из справочника products

    SavingsAccount:
      type: object
      properties:
        id:
          type: integer
          format: int64
          description: Внутренний идентификатор счёта (из последовательности БД)
        productId:
          type: integer
          format: int64
          description: Идентификатор продукта (products.id)
        absAccountNumber:
          type: string
          description: Номер счёта в АБС; отсутствует до подтверждения открытия
          nullable: true
        status:
          $ref: '#/components/schemas/AccountStatus'
        currency:
          type: string
          description: Валюта счёта, ISO 4217
          example: RUB
        cachedBalance:
          type: number
          format: decimal
          description: Последняя известная величина баланса из ответа АБС
          nullable: true
        accruedInterest:
          type: number
          format: decimal
          description: |
            Сумма рассчитанных, но ещё не выплаченных процентов. Между
            ежемесячными выплатами проценты не входят в cachedBalance;
            при выплате увеличивают баланс счёта. При закрытии счёта
            включаются в финальную выплату.
          example: 612.50
        interestRate:
          type: number
          format: decimal
          description: |
            Текущая ставка счёта, % годовых. При открытии счёта фиксируется
            значение ставки продукта; впоследствии может изменяться при
            изменении ставки продукта. О каждом изменении ставки клиент
            получает уведомление.
          example: 16.00
        openedAt:
          type: string
          format: date-time
          description: Момент подтверждения открытия АБС
          nullable: true
        closedAt:
          type: string
          format: date-time
          description: Момент закрытия счёта; отсутствует у открытых счетов
          nullable: true
        createdAt:
          type: string
          format: date-time
          description: Момент создания записи

    OperationType:
      type: string
      enum: [DEPOSIT, WITHDRAWAL, INTEREST]
      description: |
        Тип операции. INTEREST — зачисление выплаченных процентов на счёт,
        создаётся сервисом при ежемесячной выплате; клиентом не отправляется.

    CreateOperationRequest:
      type: object
      required: [type, amount]
      properties:
        type:
          type: string
          enum: [DEPOSIT, WITHDRAWAL]
        amount:
          type: number
          format: decimal
          description: |
            Сумма операции; для списания — не больше текущего баланса
            и не нарушает минимальный неснижаемый остаток продукта.
          example: 15000.00
        description:
          type: string
          description: Произвольное назначение платежа
          maxLength: 255
          nullable: true

    Operation:
      type: object
      properties:
        id:
          type: integer
          format: int64
          description: Внутренний идентификатор операции (из последовательности БД)
        absOperationId:
          type: string
          description: Идентификатор операции в АБС; заполняется из её ответа
          nullable: true
        savingsAccountId:
          type: integer
          format: int64
        type:
          $ref: '#/components/schemas/OperationType'
        amount:
          type: number
          format: decimal
        currency:
          type: string
          description: Валюта операции, ISO 4217
          example: RUB
        balanceAfter:
          type: number
          format: decimal
          description: Баланс счёта после операции (из ответа АБС)
          nullable: true
        createdAt:
          type: string
          format: date-time
          description: Момент создания записи
        postedAt:
          type: string
          format: date-time
          description: Момент проведения операции в АБС; отсутствует до проведения
          nullable: true

    OperationList:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/Operation'
        nextCursor:
          type: integer
          format: int64
          nullable: true
          description: Курсор следующей страницы; null — страниц больше нет

    Error:
      type: object
      properties:
        code:
          type: string
          description: Машинночитаемый код ошибки
          example: PRODUCT_NOT_FOUND
        message:
          type: string
          description: Описание ошибки для отображения пользователю
          example: Продукт не найден или недоступен для открытия


```
