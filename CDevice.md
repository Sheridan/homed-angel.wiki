Класс для доступа к устройствам

# Доступные методы
* `const string &name() const` - имя устройства
* `const EDeviceType &type() const` - [тип устройства](EDeviceType)
* `const string &firmware() const` - установленная в устройстве фирмварь, если есть
* `const string &manufacturerName() const` - производитель устройства
* `const string &modelName() const` - модель устройства
* `const string &description() const` - описание устройства
* `const bool &interviewFinished() const` - закончен ли уже интервью с устройством
* `const bool &supported() const` - поддерживается ли устройство в HOMEd
* `const bool &active() const` - активно ли устройство в HOMEd
* `const bool &cloud() const` - пересылается ли устройство в [HOMEd Cloud](https://wiki.homed.dev/page/Cloud)
* `const bool &discovery() const` - доступно ли устройство
* `CProperties@ properties()` - [список свойств](CProperties) устройства
* `CEndpoints@ endpoints()` - [список эндпоинтов](CEndpoints) устройства