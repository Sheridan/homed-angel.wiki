Содержит список объектов [свойств](CProperty) [устройства](CDevice)

# Доступные методы
* `const bool empty() const` - список пуст?
* `CStrings list()` - [список](CStrings) имён устройств
* `bool exists(const string &)` - проверка существования [свойства](CProperty) с заданным именем
* `CProperty@ get(const string &)` - получение [свойства](CProperty) по имени
* `CProperty@ get(const uint16 &)` - получение [свойства](CProperty) по индексу
* `uint16 size()` - количество [свойств](CProperty) 
* `CDevice @device()` - родительское [уствройство](CDevice)
* `CEndpoint @endpoint()` - родительский [эндпоинт](CEndpoint). **Внимание!** Если нет такого - вернёт [null](https://www.angelcode.com/angelscript/sdk/docs/manual/doc_script_handle.html#text:null:~:text=if(%20obj_a%20!is-,null,-)%20%7B%7D)