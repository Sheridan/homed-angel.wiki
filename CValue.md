Значения у [свойств](CProperty) может быть нескольких [типов](EPropertyValueType). Впрочем, при доступе к значению об типозависимые методы значение попробует сконвертироваться в запрашиваемый тип.

# Доступные методы
* `const string asString() const` - получить значение как строку
* `const int asInt() const` - получить значение как целое
* `const double asDouble() const` - получить значение как double
* `const bool asBool() const` - получить значение как boolean
* `const CColor@ asColor() const` - получить значение как [цвет](CColor)
* `bool isString() const` - это строка?
* `bool isInt() const` - это целое?
* `bool isDouble() const` - это double?
* `bool isBool() const` - это boolean?
* `bool isColor() const` - это [цвет](CColor)?
* `const CDateTime &timestamp() const` - [таймстамп](CDateTime) времени, когда значение было получено приложением от устройства