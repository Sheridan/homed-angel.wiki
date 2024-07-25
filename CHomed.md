Входная точка [объектной модели](object_model) устройств

# Доступные методы
* `CDevices@ devices(const EDeviceType &)` - [список устройств](CDevices) определённого [типа](EDeviceType)
* `CDevice@ device(const string &)` - доступ к [устройству](CDevice) по его имени, просматривает все типы устройств
* `CDevice@ device(const EDeviceType &, const string &)` доступ к [устройству](CDevice) по его [типу](EDeviceType) и имени
* `CEndpoint@ endpoint(const EDeviceType &, const string &, const string &)` - доступ к [эндпоинту](CEndpoint) устройтва по имени
* `CProperty@ property(const EDeviceType &, const string &, const string &)` - доступ к [свойству](CProperty) устройтва по имени
* `CProperty@ property(const EDeviceType &, const string &, const string &, const string &)` - доступ к [свойству](CProperty) эндпоинта по имени