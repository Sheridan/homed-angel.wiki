Содержит список объектов [эндпоинтов](CEndpoint)

# Доступные методы
* `const bool empty() const` - список пуст?
* `CStrings list()` - [список](CStrings) имён эндпоинтов
* `bool exists(const string &)` - проверка существования [эндпоинта](CEndpoint) с заданным именем
* `CEndpoint@ get(const string &)` - получение [эндпоинта](CEndpoint) по имени
* `CEndpoint@ get(const uint16 &)` - получение [эндпоинта](CEndpoint) по индексу
* `uint16 size()` - количество [эндпоинтов](CEndpoint)
* `CDevice @device()` - родительское [устройство](CDevice)
