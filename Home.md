## Observaciones del kata del 20/01/2017

### 
### Comportamiento polimorfo

En JavaScript no es necesario contar con clases para tener comportamiento polimorfo.  Esto lo podemos lograr configurando el ```__proto__``` de cada uno de los objetos.

Existe un concepto similar a las ```Clases``` en lenguajes tipados (ya sean de tipado estático o dinámico) que es la función como constructor y su propiedad ```prototype``` como futuro objeto ```__proto__```. 

Más allá del mecanísmo de polimorfísmo lo importartante el el concepto de **Entidad de negocio** y su **contrato asociado**.

Utilizando este mecanismo pudímos exteneder el contrato de los array para aplicar el principio de diseño [Don't Tell Ask](https://martinfowler.com/bliki/TellDontAsk.html):

```js

Array.prototype.findIfAbsentError = function(criteria, errorClass) {
    const match = this.find(criteria);

    if ( !match ) {
        throw new errorClass();
    }

    return match;
};

Array.prototype.findIfAbsentDefault = function(criteria, default) {
    return this.find(criteria) || default;
};
```

El valor por *default* nos condujo al patrón [Null Object Pattern](https://en.wikipedia.org/wiki/Null_Object_pattern). Que en el problema de calendario podría traducirce en un participante ```None``` (ver sección siguiente).

### Single Responsability

Debido a que el *Calendario* rompía este prencipio de diseño esto nos forzó a agregar **if** en el método ```addEvent``` del calendario para poder manejar varios tipos de participantes (Attendee).

Aquí listo como quedo el código luego de resolver el problema utilizando ifs:

```js

Calendar.prototype.addEvent = function(event) {
    const overlaped = this.events.find( (e) => Calendar.areOverlaped(e, event) );

    if ( overlaped ) {
        const resource = event.attendes.find( (a) => this.getResource(a) ),
              group = event.attendes.find( (a) => this.getGroup(a) );

        if ( resource ) {
            throw new Error();
        }

        if ( group && this.areThereBusyMembers(group, overlaped.attendes, event.from) ) {
            throw new Error();
        }
    }
    this.events.push(event);
};
```

#### PROBLEMAS
- Violar el principio de diseño de Single Responsabilitity favorece la utilización de if (Y cuál es el problema con esto, no?)
- No dar entidad a los elementos del negocio favorece la utilización de ifs y afecta la extensibilidad del modelo.

#### Posible solución:

Surgió entonces la necesidad de distribuir estas responsabilidades entre otras clases **dando entidad** a los objetos del negocio, fue entonces que surgió el concepto de *Attendee* ya no solo como un comentario del código sino como una entidad propiamente dicha.  

Tanto el *Resource* como *Person* son *Attendee* que cumplen con un mismo contrato.  Listo el contrato de *Person*:

```js
module.exports = {
    events: [],

    addEvent: function(event) {
        this.events.push(event);
    },

    isBusy: function(when) {
        return this.events.some(
            (e) =>
                e.attendes.indexOf( this.name ) !== -1 &&
                ( when >= new Date(e.from) && when <= new Date(e.to) )
        );
    },

    isEqual: function(other) {
        return this.name === other.name;
    }
};
```

Aquí el contrato de *Resource*:

```js
module.exports = {
    events: [],

    addEvent: function(event) {
        const overlaped = this.events.find(
            (e) =>
                ( event.to >= e.from && event.to <= e.to ) ||
                ( event.from >= e.from && event.from <= e.to )
        );

        if ( overlaped ) {
            throw new Error();
        }

        this.events.push(event);
    },

    isBusy: function(when) {
        return this.events.some(
            (e) =>
                e.attendes.indexOf( this.name ) !== -1 &&
                ( when >= new Date(e.from) && when <= new Date(e.to) )
        );
    },

    isEqual: function(other) {
        return this.name === other.name;
    }
};
```

Ahora la responsabilidad de registrarse en un evento es de cada uno de los attendees.

Con este modelo en mente nos quedó ```addEvent``` de la siguiente manera: 

```js
Calendar.prototype.addAttendes = function(attendes) {
    attendes = attendes.filter( (attende) => !this.attendes.find( (a) => a.isEqual(attende) ) ).map( (a) => {
        a.__proto__ = this.protocol(a);
        return a;
    });
    Array.prototype.push.apply(this.attendes, clone(attendes));
};
```

#### Ventajas nueva solución (en función de los cambios de requerimientos)

- Si planteamos un cambio de requerimiento, por ejemplo un nuevo attendee *Team* que solo puede asistir si y solo si todos los grupos del equipo pueden asistir. Esto implica que toda la complejidad de este nuevo requerimiento queda encapsulada/oculta dentro de *Team*  y ningún código existente sufre modificación salvo la selección de contrato. 

- Si la manera de identificar al usuario ahora en lugar de ser vía nombre es por DNI en el caso de persona, Nombre en el caso de Team y Recurso el cambio solo impacta a la entidad que corresponde (Persona, Team y recurso respectivamente).

Código de *Team*:

```js 
module.exports = {
    events: [],

    addEvent: function(event, attendes) {
        this.attendes = attendes;

        if ( this.attendesWichAreMembers().some( (m) => m.isBusy(event.from) ) ) {
            throw new Error();
        }

        this.events.push(event);
    },

    isBusy: function(when) {
        return this.events.some(
            (e) =>
                e.attendes.indexOf( this.name ) !== -1 &&
                ( when >= new Date(e.from) && when <= new Date(e.to) )
        );
    },

    attendesWichAreMembers: function() {
        return this.attendes.filter( (a) => this.members.indexOf(a.name) !== -1 );
    },

    isEqual: function(other) {
        return this.name === other.name;
    }
};
```