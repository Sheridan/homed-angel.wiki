Содержит в себе объекты [устройств](CDevice)

# Доступные методы
# Доступные методы
* `const bool empty() const` - список пуст?
* `const EDeviceType &type() const` - [тип](EDeviceType) устройств
* `CStrings list()` - [список](CStrings) имён устройств
* `bool exists(const string &)` - проверка существования [устройства](CDevice) с заданным именем
* `CDevice@ get(const string &)` - получение [устройства](CDevice) по имени
* `CDevice@ get(const uint16 &)` - получение [устройства](CDevice) по индексу
* `uint16 size()` - количество [устройств](CDevice)