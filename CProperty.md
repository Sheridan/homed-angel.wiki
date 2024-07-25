Так сказать, основная рабочая лошадка при работе с устройствами. Даёт доступ к данным и истории, позволяет управлять устройством.

# Доступные методы
* `const string &name() const` - имя свойства
* `const bool &readonly() const` - свойство только чтения?
* `const EPropertyValueType &valueType() const` - [тип значения](EPropertyValueType) устройства
* `const CStrings &enumerate() const` - список возможных значений, если тип - [`pvtEnum`](EPropertyValueType)
* `const double &min() const` - минимально возможное значение, если тип - [`pvtInt` или `pvtDouble`](EPropertyValueType)
* `const double &max() const` - максимально возможное значение, если тип - [`pvtInt` или `pvtDouble`](EPropertyValueType)
* `const double &step() const`  - минимальный шаг смены значения, если тип - [`pvtInt` или `pvtDouble`](EPropertyValueType)
* `CStorage @storage()` - доступ к [хранилищу](CStorage) значений
* `const CValue &last() const` - доступ к актуальному [значению](CValue)
* `const string type() const` - строковое представление [типа значения](EPropertyValueType)
* `CDevice @device()` - родительское [устройство](CDevice)
* `CEndpoint @endpoint()` - родительский [эндпоинт](CEndpoint). **Внимание!** Если нет такого - вернёт [null](https://www.angelcode.com/angelscript/sdk/docs/manual/doc_script_handle.html#text:null:~:text=if(%20obj_a%20!is-,null,-)%20%7B%7D)
* `void subscribe(const string &script_name, const string &functionName, const bool &changedOnly)` - подписка на изменения значения
* `void set(const string &)` - установка значения, применяется для управления устройством
* `void set(const int &)` - установка значения, применяется для управления устройством
* `void set(const double &)` - установка значения, применяется для управления устройством
* `void set(const bool &)` - установка значения, применяется для управления устройством
* `void set(const CColor &)` - установка значения, применяется для управления устройством
* `void set(const CValue &)` - установка значения, применяется для управления устройством

# Подписка на изменения
Для реагирования на изменение состояний устройств нужно подписываться на изменения значений. Это осуществляется при помощи метода `subscribe(const string &script_name, const string &functionName, const bool &changedOnly)`.

## Параметры `subscribe`
* `script_name` - значение переменной script_name. 
* `functionName` - функция в скрипте, которая будет вызываться при прилетевшем изменении
* `changedOnly` - создавать событие изменения только если значение свойства действительно изменилось.

## Пример скрипта
```as
void onDetected(CProperty @property)
{
  if(property.last().asBool())
  {
    homed.property(dtZigbee, "LightRelay", "1", "status").set("on");
  }
  else
  {
    homed.property(dtZigbee, "LightRelay", "1", "status").set("off");
  }
}

void initialize()
{
  homed.property(dtZigbee, "HumanDetector", "occupancy").subscribe(script_name, "onDetected", true);
}
```