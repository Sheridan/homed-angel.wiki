Хранилище предназначено для хранения истории [значений](CValue). Размер истории настраивается а опции [`scripting.values_history_count`](configuration).

# Доступные методы

* `uint16 count() const` - количество хранящихся значений
* `bool empty() const` - а вообще что нибудь тут хранится?
* `void clear()` - Очистка хранилища
* `CValues list() const` - массив [значений](CValue)
* `const string type() const` - строковое представление типа [значения](CValue)
* `const CValue &last() const` - актуальное [значение](CValue)
* `const CValue &at(uint) const` - доступ к [значению](CValue) по его индексу
* `CProperty @property()` - родительское [свойство](CProperty)