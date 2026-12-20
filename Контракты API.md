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
        и минимальный неснижаемый остаток. 
      parameters:
        - $ref: '#/components/parameters/Page'
        - $ref: '#/components/parameters/LimitProducts'
        - name: accrualBasis
          in: query
          required: false
          description: |
            Фильтр по основе начисления процентов. Если не указан -
            возвращаются продукты со всеми основами начисления.
          schema:
            $ref: '#/components/schemas/AccrualBasis'
        - name: sortOrder
          in: query
          required: false
          description: |
            Направление сортировки по ставке. DESC (по умолчанию) -
            от более выгодных к менее выгодным; ASC - от менее выгодных
            к более выгодным.
          schema:
            type: string
            enum: [ASC, DESC]
            default: DESC

      responses:
        '200':
          description: Страница списка продуктов
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProductList'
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
        в АБС - доисполняет открытие (статус ACTIVE, событие уведомления);
        если АБС отвечает, что счёт не создавался - удаляет запись как
        несостоявшуюся попытку; если АБС недоступна - счёт остаётся в OPENING
        и отображается со статусом «Открывается».
      parameters:
        - $ref: '#/components/parameters/Page'
        - $ref: '#/components/parameters/LimitAccounts'
        - name: sortOrder
          in: query
          required: false
          description: |
            Направление сортировки по балансу. DESC (по умолчанию) -
            от счетов с большим балансом к меньшим; ASC - от меньших
            к большим.
          schema:
            type: string
            enum: [ASC, DESC]
            default: DESC
      responses:
        '200':
          description: Страница списка счетов клиента (возможно, пустая)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SavingsAccountList'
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
        Валидация параметров запроса выполняется до обращения к
        справочнику продуктов: при некорректном запросе возвращается
        400 без чтения БД. Если продукт не найден или отключён
        из продажи (is_active = false), возвращается 404.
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
        '404':
          description: |
            Продукт не найден или недоступен для открытия
            (отсутствует в справочнике products либо is_active = false).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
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
      summary: Получение данных накопительного счёта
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
        и остаток счёта выводится целиком - переводится на счёт клиента
        в рамках операции закрытия (финальная выплата).
        Финальная выплата состоит из двух операций: зачисление всех
        рассчитанных, но не выплаченных процентов (INTEREST; при основе
        MIN_BALANCE предварительно выполняется доначисление за неполный
        период - от дня, следующего за последней выплатой, до даты
        закрытия включительно) и вывод остатка счёта (WITHDRAWAL).
        Синхронно вызывает АБС: закрытие счёта проводится и на стороне
        АБС, номер счёта сохраняется, публикуется событие ACCOUNT_CLOSED.
        Повторный запрос по счёту, который уже закрыт или закрывается,
        возвращает его актуальное состояние (200), вызов АБС не повторяется.
        При таймауте АБС счёт остаётся в статусе ACTIVE; повторный запрос
        возобновляет закрытие для того же счёта - идемпотентность на стороне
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
            Фильтр по типу операции. Если не указан - возвращаются операции
            всех типов.
          schema:
            $ref: '#/components/schemas/OperationType'
        - $ref: '#/components/parameters/Page'
        - $ref: '#/components/parameters/LimitOperations'
        - name: sortOrder
          in: query
          required: false
          description: |
            Направление сортировки по дате проведения операции. DESC
            (по умолчанию) - от свежих операций к более старым;
            ASC - от старых к свежим.
          schema:
            type: string
            enum: [ASC, DESC]
            default: DESC
      responses:
        '200':
          description: Страница списка операций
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
      description: |
        Bearer-токен (JWT), полученный после аутентификации клиента.
        Передаётся в заголовке Authorization: Bearer <token>.

  parameters:
    IdempotencyKey:
      name: X-Idempotency-Key
      in: header
      required: true
      description: |
        Ключ идемпотентности. Генерируется клиентом, сохраняется
        до получения итогового ответа и повторно отправляется при повторе
        запроса. 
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
    Page:
      name: page
      in: query
      required: false
      description: Номер страницы, начиная с 1. По умолчанию - 1.
      schema:
        type: integer
        minimum: 1
        default: 1
    LimitProducts:
      name: limit
      in: query
      required: false
      description: |
        Количество продуктов на странице. При попытке запроса значения, 
        отличающегося от перечня enum -в ответе возвращать значение default
      schema:
        type: integer
        enum: [2, 4]
        default: 4
    LimitAccounts:
      name: limit
      in: query
      required: false
      description: |
        Количество счетов на странице. При попытке запроса значения, 
        отличающегося от перечня enum -в ответе возвращать значение default
      schema:
        type: integer
        enum: [2, 4]
        default: 4
    LimitOperations:
      name: limit
      in: query
      required: false
      description: |
        Количество операций на странице. При попытке запроса значения, 
        отличающегося от перечня enum -в ответе возвращать значение default
      schema:
        type: integer
        enum: [5, 10]
        default: 10

  responses:
    BadRequest:
      description: |
        Некорректный запрос: параметры не прошли валидацию
        (формат, обязательные поля, типы значений).
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Unauthorized:
      description: Токен невалиден или протух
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
      description: |
        Ресурс не найден: для операций со счетами - счёт не существует
        или недоступен текущему клиенту.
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
      description: Продукт накопительного счёта из справочника products.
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
            к вновь открываемым счетам и - с даты вступления изменений -
            к действующим счетам данного продукта.
          example: 16.00
        accrualBasis:
          $ref: '#/components/schemas/AccrualBasis'
        minBalance:
          type: number
          format: decimal
          description: |
            Минимальный неснижаемый остаток, ниже которого не может опуститься
            баланс счёта (0 - ограничений нет).
          example: 1000.00
        minTopUpAmount:
          type: number
          format: decimal
          description: Минимальная сумма пополнения
          example: 100.00
        rateEffectiveFrom:
          type: string
          format: date
          description: Дата, с которой действует текущая ставка продукта.
          example: 2026-12-01

    ProductList:
      type: object
      description: Страница списка продуктов.
      required: [items, page, limit, total, totalPages]
      properties:
        items:
          type: array
          description: Продукты текущей страницы.
          items:
            $ref: '#/components/schemas/Product'
        page:
          type: integer
          description: Текущая страница (равна параметру запроса page).
        limit:
          type: integer
          description: Размер страницы (равен параметру запроса limit).
        total:
          type: integer
          description: Общее количество продуктов в справочнике, доступных для открытия.
        totalPages:
          type: integer
          description: Общее количество страниц с учётом limit.

    AccountStatus:
      type: string
      description: |
        Статус счёта. OPENING - переходное состояние между созданием записи
        и подтверждением открытия от АБС.
      enum: [OPENING, ACTIVE, BLOCKED, CLOSED]

    OpenSavingsAccountRequest:
      type: object
      description: Тело запроса на открытие накопительного счёта.
      required: [productId]
      properties:
        productId:
          type: integer
          format: int64
          description: Идентификатор продукта из справочника products

    SavingsAccount:
      type: object
      description: Накопительный счёт клиента.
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

    SavingsAccountList:
      type: object
      description: Страница списка счетов клиента.
      required: [items, page, limit, total, totalPages]
      properties:
        items:
          type: array
          description: Счета текущей страницы
          items:
            $ref: '#/components/schemas/SavingsAccount'
        page:
          type: integer
          description: Текущая страница (равна параметру запроса page).
        limit:
          type: integer
          description: Размер страницы (равен параметру запроса limit).
        total:
          type: integer
          description: Общее количество счетов клиента.
        totalPages:
          type: integer
          description: Общее количество страниц с учётом limit.
    AccrualBasis:
      type: string
      description: |
        Основа начисления процентов:
        DAILY_BALANCE - проценты рассчитываются ежедневно, по остатку
        счёта на конец каждого дня периода;
        MIN_BALANCE - проценты рассчитываются за период по минимальному
        остатку на счёте в течение периода.
        Выплата начисленных процентов в обоих случаях производится
        на счёт ежемесячно, в первый рабочий день следующего месяца.
        При закрытии счёта до конца периода расчёт выполняется
        за фактическое число дней от последней выплаты до даты закрытия.
      enum: [DAILY_BALANCE, MIN_BALANCE]
      example: DAILY_BALANCE

    OperationType:
      type: string
      enum: [DEPOSIT, WITHDRAWAL, INTEREST]
      description: |
        Тип операции. DEPOSIT - пополнение счёта, WITHDRAWAL - списание
        со счёта, INTEREST - зачисление выплаченных процентов на счёт;
        создаётся сервисом при ежемесячной выплате, клиентом не отправляется.

    CreateOperationRequest:
      type: object
      description: Тело запроса на создание операции по счёту.
      required: [type, amount, counterpartyAccountId]
      properties:
        type:
          type: string
          enum: [DEPOSIT, WITHDRAWAL]
          description: |
            Тип создаваемой операции: DEPOSIT — пополнение (зачисление
            со счёта-источника), WITHDRAWAL — списание (перевод на
            счёт-получателя).
        counterpartyAccountNumber:
          type: string
          description: |
            Cчёт контрагента из АБС: для DEPOSIT —
            счёт-источник зачисления, для WITHDRAWAL — счёт-получатель.
            Должен быть счётом текущего клиента, отличаться от счёта,
            в пути запроса, и иметь статус ACTIVE.
        amount:
          type: number
          format: decimal
          description: |
            Сумма операции в валюте счёта. Для WITHDRAWAL — не больше
            текущего баланса и не нарушает минимальный неснижаемый
            остаток продукта; для DEPOSIT — не меньше минимальной суммы
            пополнения продукта (minTopUpAmount).
          example: 15000.00
        description:
          type: string
          description: Произвольное назначение платежа
          maxLength: 255
          nullable: true

    Operation:
      type: object
      description: Операция по накопительному счёту.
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
          description: Идентификатор счёта, к которому относится операция
        type:
          $ref: '#/components/schemas/OperationType'
        amount:
          type: number
          format: decimal
          description: |
            Сумма операции в валюте счёта: для DEPOSIT и INTEREST -
            зачисленная сумма, для WITHDRAWAL - сумма списания.
        currency:
          type: string
          description: Валюта операции
          example: RUB
        balanceAfter:
          type: number
          format: decimal
          description: Баланс счёта после операции (из ответа АБС)
          nullable: true
        counterpartyAccountNumber:
          type: string
          description: |
            Номер счёта-контрагента для отображения в истории операций;
            заполняется из справочника на момент проведения операции.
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
      description: Страница списка операций.
      required: [items, page, limit, total, totalPages]
      properties:
        items:
          type: array
          description: |
            Операции текущей страницы, отсортированные по postedAt DESC -
            от свежих к более старым.
          items:
            $ref: '#/components/schemas/Operation'
        page:
          type: integer
          description: Текущая страница (равна параметру запроса page).
        limit:
          type: integer
          description: Размер страницы (равен параметру запроса limit).
        total:
          type: integer
          description: Общее количество операций по счёту с учётом фильтра type.
        totalPages:
          type: integer
          description: Общее количество страниц с учётом limit.

    Error:
      type: object
      description: Единый формат тела ошибочных ответов.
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
