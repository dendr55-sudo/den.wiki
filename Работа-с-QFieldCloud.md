**Вариант 1. Работа с QFieldCloud (облачная синхронизация)**<br>
Используется, если есть стабильный интернет (или VPN для доступа к app.qfield.cloud).<br>
    Настройте Default cloud directory, URL сервера, при необходимости включите Stay signed in.<br>
    Авторизуйтесь в QFieldCloud через панель инструментов.<br>
    Загружайте проект в облако и скачивайте его на телефон через приложение QField.<br>
    Изменения, сделанные в поле, синхронизируются с облаком при появлении сети.<br>
    Важно: облачная синхронизация требует подключения к серверу QFieldCloud. Без интернета или VPN из РФ этот способ может быть недоступен.<br>

**Вариант 2. Работа без облака (только упаковка, офлайн)**
Полностью автономный способ. Не требует интернета и VPN.<br>
Параметр Default cloud directory можно оставить любым — он не влияет на упаковку.<br>
Порядок работы<br>
    В QGIS упакуйте проект в папку Default packaging export directory (D:\QFieldToPhone).<br>
    QFieldSync создаст подпапку с проектом и всеми данными.<br>
    Скопируйте эту папку на телефон (через USB или Wi-Fi).<br>
    Работайте в QField офлайн.<br>
    По возвращении скопируйте папку с телефона в Default packaging import directory (D:\QFieldPacket).<br>
    В QGIS выполните импорт изменений из этой папки.<br>

Настройки для офлайн-режима<br>
    Default packaging import directory — D:\QFieldFromPhone<br>
    Default packaging export directory — D:\QGISToPhone<br>
    Show packaging actions in the toolbar — включить для быстрого доступа к кнопкам.<br>