# JDK

Сборка образов **JDK/JRE** на базе открытого OpenJDK. [**Azul Zulu**](https://www.azul.com/downloads) - дистрибутив компании Azul Systems, [**Axiom JDK**](https://lk.axiomjdk.ru/Axiom-JDK) - российский дистрибутив OpenJDK. Образы используются как базовые для Java-приложений стека.

## Сборка образа

Аргументы сборки перечислены в файле [.arg.tmpl](build/.arg.tmpl).

> [!NOTE]
> Тег `JDK_TAG` формируется автоматически при сборке (`axiom/<kit>:<версия>` для `JDK_PROD=Axiom` или `azulzulu/<kit>:<версия>` для `JDK_PROD=AzulZulu`).

### Значимые аргументы сборки

#### Azul Zulu

- `JDK_AZUL_KIT`     - тип поставки: `jdk`, `jre`, `fx-jdk`, `fx-jre` (по умолчанию `jre`).
- `AZUL_VERSION`     - версия дистрибутива Azul (например, `17.64.17`).
- `JDK_AZUL_VERSION` - версия JDK Azul (например, `17.0.18+8`).

#### Axiom JDK

- `JDK_AXIOM_TYPE`    - тип поставки: `pro`, `pro-full`, `runtime-pro`, `runtime-pro-full` (по умолчанию `runtime-pro-full`).
- `JDK_AXIOM_VERSION` - версия дистрибутива Axiom.

#### Общие параметры

- `JDK_PROD`          - производитель JDK: `Axiom` или `AzulZulu`.
- `JDK_MAJOR_VERSION` - мажорная версия Java.
