Стандартное представление RGB цвета, с значениями каждого компонента в пределах 0-255.

# Конструкторы
* `CColor()` - конструктор по умолчанию, чёрный цвет.
* `CColor(uint8 R, uint8 G, uint8 B)` - с указанием компонентов цвета
* `CColor(const int &in)` - преобразование целого в цвет
* `CColor(const string &in)` - из строкового представления цвета
* `CColor(const CColor &in)` - конструктор копирования

# Доступные методы
* `uint8 R() const` - компонента R
* `uint8 G() const` - компонента G
* `uint8 B() const` - компонента B
* `string asHexString() const` - представление в виде html цвета, например `#ff00ff`
* `int asInt() const` - представление в виде целого числа


## Подробнее про строковое представление
В качестве строки можно передать несколько типов значений
* html представление цвета
* Строку `random`, цвет будет случайным
* Один из именованных цветов
### Именованные цвета
* aliceblue
* antiquewhite
* aqua
* aquamarine
* azure
* beige
* bisque
* black
* blanchedalmond
* blue
* blueviolet
* brown
* burlywood
* cadetblue
* chartreuse
* chocolate
* coral
* cornflowerblue
* cornsilk
* crimson
* cyan
* darkblue
* darkcyan
* darkgoldenrod
* darkgray
* darkgreen
* darkkhaki
* darkmagenta
* darkolivegreen
* darkorange
* darkorchid
* darkred
* darksalmon
* darkseagreen
* darkslateblue
* darkslategray
* darkturquoise
* darkviolet
* deeppink
* deepskyblue
* dimgray
* dodgerblue
* firebrick
* floralwhite
* forestgreen
* fuchsia
* gainsboro
* ghostwhite
* gold
* goldenrod
* gray
* green
* greenyellow
* honeydew
* hotpink
* indianred
* indigo
* ivory
* khaki
* lavender
* lavenderblush
* lawngreen
* lemonchiffon
* lightblue
* lightcoral
* lightcyan
* lightgoldenrodyellow
* lightgray
* lightgreen
* lightpink
* lightsalmon
* lightseagreen
* lightskyblue
* lightslategray
* lightsteelblue
* lightyellow
* lime
* limegreen
* linen
* magenta
* maroon
* mediumaquamarine
* mediumblue
* mediumorchid
* mediumpurple
* mediumseagreen
* mediumslateblue
* mediumspringgreen
* mediumturquoise
* mediumvioletred
* midnightblue
* mintcream
* mistyrose
* moccasin
* navajowhite
* navy
* oldlace
* olive
* olivedrab
* orange
* orangered
* orchid
* palegoldenrod
* palegreen
* paleturquoise
* palevioletred
* papayawhip
* peachpuff
* peru
* pink
* plum
* powderblue
* purple
* rebeccapurple
* red
* rosybrown
* royalblue
* saddlebrown
* salmon
* sandybrown
* seagreen
* seashell
* sienna
* silver
* skyblue
* slateblue
* slategray
* snow
* springgreen
* steelblue
* tan
* teal
* thistle
* tomato
* turquoise
* violet
* wheat
* white
* whitesmoke
* yellow
* yellowgreen