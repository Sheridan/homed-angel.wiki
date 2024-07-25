Входная точка [объектной модели](object_model) устройств

# Доступные методы
* `CDevices@ devices(const EDeviceType &in)` - [список устройств](CDevices) определённого [типа](EDeviceType)
* `CDevice@ device(const string &in)` - доступ к [устройству](CDevice) по его имени, просматривает все типы устройств
* `CDevice@ device(const EDeviceType &in, const string &in)` доступ к [устройству](CDevice) по его [типу](EDeviceType) и имени
* `CEndpoint@ endpoint(const EDeviceType &in, const string &in, const string &in)` - доступ к [эндпоинту](CEndpoint) устройтва по имени
* `CProperty@ property(const EDeviceType &in, const string &in, const string &in)` - доступ к [свойству](CProperty) устройтва по имени
* `CProperty@ property(const EDeviceType &in, const string &in, const string &in, const string &in)` - доступ к [свойству](CProperty) эндпоинта по имени