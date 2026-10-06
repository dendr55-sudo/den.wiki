**QFieldCloud Setting**

1 Default cloud directory (D:\QFieldFromCloud)- Папка на вашем компьютере, куда будут скачиваться проекты из *облака*.<br>
2 List of used URLs server - Адрес сервера QFieldCloud. По умолчанию это https://app.qfield.cloud/.<br>
3 Stay signed in: Сохранять авторизацию.<br>
4 Default packaging import directory (D:\QFieldPacket) —  используется при импорте упакованных проектов с телефона через USB или WI-FI<br>
5 Default packaging export directory (D:\QFieldToPhone) — хранит готовый пакет (проект + данные), который вы потом скопируете на телефон. <br>
6 Show packaging actions in the toolbar — если галочка стоит, на панели инструментов QGIS появятся кнопки для быстрой упаковки и импорта. Это очень удобно

Если вы не используете QFieldCloud (работаете только офлайн через упаковку), параметр Default cloud directory можно оставить любым — он не влияет на упаковку. Главное — правильно настроить Packaging import/export.

1. Вы упаковываете проект в QFieldToPhone.
2. Копируете пакет на телефон.
3. Работаете в поле.
4. Скидываете пакет с телефона в D:\QFieldFromPhone через USB/wi-fi.

**На веб-сайте QFieldCloud (раздел Settings проекта)**
*On demand attachment files download*: Включает загрузку вложений (фото, PDF) только по запросу, а не сразу. Это экономит место на устройстве.
*Restrict project files:* Ограничивает доступ к файлам проекта.


: офлайн-работа без VPN
Суть

Плагин QField в QGIS позволяет подготовить проект для мобильного приложения QField и работать с ним полностью офлайн — без интернета и VPN. Для этого используется упаковка проекта, а не облачная синхронизация QFieldCloud.
Настройка в QGIS

Откройте: Параметры → QField.
QFieldCloud Settings

    Default cloud directory — папка для облачных проектов (можно не использовать).

    List of used URLs server — https://app.qfield.cloud/. Из России может требовать VPN.

    Stay signed in — сохранять авторизацию.

    Если нужна работа без VPN — не используйте QFieldCloud. Переходите к разделу Packaging.

Packaging Settings (ключевой раздел)

    Default packaging import directory — куда сохраняются готовые пакеты для экспорта.

    Default packaging export directory — откуда берутся данные при упаковке.

    Show packaging actions in the toolbar — recommended: включить. Добавит кнопки упаковки на панель инструментов.

Рекомендуется задать отдельные папки, например:

    D:\QField\Cloud — для облака.

    D:\QField\Packaging — для упаковки.

    D:\QField\Projects — для исходных проектов.

Рабочий процесс (без VPN)

    Подготовка в QGIS — создайте проект, добавьте слои (вектор, растр).

    Упаковка — нажмите кнопку упаковки на панели инструментов. QGIS создаст папку со всеми данными.

    Перенос на телефон — скопируйте папку через USB или по локальной сети (Syncthing, FTP).

    Работа в QField — откройте папку в приложении QField. Работайте офлайн.

    Возврат данных — скопируйте папку обратно на компьютер и импортируйте изменения в QGIS.

Важно

    QFieldCloud может быть недоступен из РФ без VPN.

    Упаковка (Packaging) даёт полную независимость от внешних серверов.

    Для запуска QGIS с параметрами используйте qgis.bat, для ярлыка на панели задач — qgis-bin.exe (см. заметку «Два способа запуска QGIS»).