
## Nomenclaturas
- Variables privadas y no estáticas en una clase inician con 'm'
- Campos estáticos inician con 's'
- Variables finales y estáticas con nomenclatura ALL_CAPS_WITH_UNDERSCORES

```
public class MyClass {
    public static final int SOME_CONSTANT = 42;
    public int publicField;
    private static MyClass sSingleton;
    int mPackagePrivate;
    private int mPrivate;
    protected int mProtected;
}
```

- Iniciar nombre de interfaces con 'I' (ej. IRestaurantsAdapter)
- Activities terminan con 'Activity'(ej. CategoriesActivity)
- Fragments terminan con 'Fragment' (ej. CategoriesFragment)
- Adapter terminan con 'Adapter' (ej. CategoriesAdapter)

##Interfaz Gráfica
- Layout de Activity inicia con 'act_'
- Layout de Fragment inicia con 'frg_'
- Layout para Adapter inicia con 'row_'
- Vistas (o controles) inician con el nombre del elemento (Ej. TextView -> tv_) usando como nomenclatura Underscore.
- Styles con nomenclatura UpperCamelCase (Ej: Separator, MainTitle)
- Usar tools (http://schemas.android.com/tools) para setear valores *sólo en tiempo de diseño* 

```
//act_categories.xml
//frg_categories.xml
//row_category.xml

<ImageView 
    android:id="@+id/iv_background" 
    style=@"style/MainTitle"
    tools:src="@drawable/foo"
/>
```
##Control de flujo
- Usar *siempre* llaves donde sea posible usarlas (if, for..), para evitar problemas como los de [Apple](http://embeddedgurus.com/barr-code/2014/03/apples-gotofail-ssl-security-bug-was-easily-preventable/)

```
if(condition) body(); // :(

if(condition)
    body();  // :(

if(condition){
    body(); // :D
}
```

##Otros
- *Siempre* dejar al menos un espacio entre elementos.

```
String foo="pikachu!"; // :(
String foo = "pikachu!"; // :)
```

## Nomenclatura ID XML

| Element            | Prefix            |
| -----------------  | ----------------- |
| `TextView`           | `tv_`             |
| `ImageView`          | `img_`            | 
| `Button`             | `btn_`           |   
| `Menu`               | `menu_`             |

## Rendimiento
- Evitar usar _this_
- Tratar de implementar campos 'static final' encapsulados en una interface en lugar de _Enums_ (los enums tienen un performance mucho menor a una simple variable).