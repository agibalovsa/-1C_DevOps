# Vanessa Automation

[**Vanessa Automation**](https://github.com/Pr-Mex/vanessa-automation) - open-source проект сообщества 1С (автор Pr-Mex) для автоматизации тестирования приложений на 1С:Предприятие. Позволяет описывать сценарии на Gherkin/BDD и выполнять их совместно с Vanessa-ADD и менеджером тестирования.

## Сборка образа

Аргументы сборки перечислены в файле [.arg.tmpl](build/.arg.tmpl).

> [!NOTE]
> Тег собираемого образа `VANESSA_TAG` формируется автоматически при сборке (`vanessa-automation:<версия>`).

### Значимые аргументы сборки

- `NETHASP_IP`      - IP-адрес сервера лицензий HASP.
- `VANESSA_VERSION` - версия Vanessa Automation.
