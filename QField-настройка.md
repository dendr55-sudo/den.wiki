**QFieldSync/Preferences** - setting<br>
1 Default cloud directory (D:\QFieldFromCloud)- Папка на вашем компьютере, куда будут скачиваться проекты из *облака*.<br>
2 List of used URLs server - Адрес сервера QFieldCloud. По умолчанию это https://app.qfield.cloud/.<br>
3 Stay signed in: Сохранять авторизацию.<br>

4 Default packaging import directory (D:\QFieldFromPhone) —  используется при импорте упакованных проектов с телефона через USB или WI-FI<br>
5 Default packaging export directory (D:\QGISToPhone) — готовый пакет (проект + данные) для копирования на телефон. <br>
6 Show packaging actions in the toolbar — если галочка стоит, на панели инструментов QGIS появятся кнопки для быстрой упаковки и импорта. Это очень удобно

Если вы не используете QFieldCloud (работаете только офлайн через упаковку), параметр Default cloud directory можно оставить любым — он не влияет на упаковку. Главное — правильно настроить Packaging import/export.

1. Вы упаковываете проект в D:\QGISToPhone (5).
2. Копируете пакет на телефон.
3. Работаете в поле.
4. Скидываете пакет с телефона в D:\QFieldFromPhone через USB/wi-fi (4).

**офлайн-работа без VPN**
Плагин QField в QGIS позволяет подготовить проект для мобильного приложения QField и работать с ним полностью офлайн — без интернета и VPN. Для этого используется упаковка проекта, а не облачная синхронизация QFieldCloud.


**На веб-сайте QFieldCloud (раздел Settings проекта)**<br>
*On demand attachment files download*: Включает загрузку вложений (фото, PDF) только по запросу, а не сразу. Это экономит место на устройстве.<br>
*Restrict project files:* Ограничивает доступ к файлам проекта.<br>
