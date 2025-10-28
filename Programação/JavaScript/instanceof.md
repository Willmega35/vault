Esse operador testa se os objetos do, em seus Prototype, a função construtoras.
```JS
objeto instanceof construtor
```
- **`Objetto`**: O objeto a ser testado
- **`construtor`**: Função construtora a ser verificada.
Esse operador testa o método construtor, como [[function]], [[Classe|classes]], e tipos primitivos ([[array]], [[number]]).
```JS
// definindo construtores
function C() {}
function D() {}

var o = new C();

// true, porque: Object.getPrototypeOf(o) === C.prototype
o instanceof C;

// false, porque D.prototype não está no prototype desse objeto
o instanceof D;

o instanceof Object; // true, porque:
C.prototype instanceof Object; // true

C.prototype = {};
var o2 = new C();

o2 instanceof C; // true

// false, porque C.prototype não está mais no prototype desse objeto
o instanceof C;

D.prototype = new C(); // use inheritance
var o3 = new D();
o3 instanceof D; // true
o3 instanceof C; // tru
```
