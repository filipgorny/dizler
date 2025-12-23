# What is Dizler

Dizler is a web framework, written in Go lang. It has it's own dialect of Javascript, it's own keywords and
syntax. It is compatible with Typescript, so user can use types wherever she wants. It compiles to pure
typescript, as a first step - and optional the only one, but as a default behaviour of the executable,
after transcribing to ts, it compiles to pure javascript, and is minified, with creating chunks if nessecary
(for example when using router). It emphasizes SSG, when rendering whole apps.

## Most common usage of Dizler

Dizler is component based framework, witn functionality inspired by React. The web app is composed with components
declared as the following code example displays:

```
component Counter {
    state value = 0;

    return <input type="number">{value}</input>
    <button onClick={value--}>Decrease<button>
    <button onClick={value++}>Increase</button>
}
```

As you see, there is no need for a root tag which includes every subtag. Dizler automaticaly creates in such cases built in <Fragment> component.
The html like syntax is called XSDom. Files with components have `.xs` extension.

Another important thing, that is different from React, is the fact that everything
in the XSDom that is surrounded by curly braces, is evaluated as a Typescript code.
In this way we dont need to create functions for `onClick`, cause we can just type
simple code of what should happen and it will be executed.
If the the result of execution is a primitive value,
it is being rendered into the result. So we can use curly braces and specify the 
variable name, and it will be included into rendered html.

We can also use javascript loops like this:

```
component Fruits {
    const fruties = ["orange", "lemon", "apple", "banan", "strawbery"];

    return <h1>Fruits</h1>
        <ul>
        {for const fruit from fruits {
            <li>{fruit}</li>w
        }}
        </ul>
}
```

If the compiler recgnized that in the curly bracse there are html tags (the string starts with "<"), it will threat
it as a sub-XSDom and render it.

## XSDom

XSDom is a name of the html like syntax, that is used to define how the DOM will be modified when the component is rendered
Compiler never let to compile the tags tree that is not closed properly or wil other erros. It is recommende to keep the tags tree
clean and easy to understand for everyone, not just an author.


## Passing properties

Each component can have properties passed via component's tag's attributes. For example:

```
<Airport name="London Luton"/>
```

The declaration of such class should look like:

```
componennt Airport(name: string) {
    return <h1>{name}</h1>
}
```


## Styling

```
comopnent Title(label: string) {
    css {
        .title {
            font-size: 24px;
            font-weight: bold;
            color: #000;
        }
    }

    return <h1 class=".title">{label}</h1>
}

We can use "class" instead of "className" cause the transpiler detects that we are in the XSDom part of the component declaration.
Classes's names are "name mangled", so we don't havet to worry about a conflict.

## State

In the examples above we had been using a `state` keyword, which declares a variable the holds
a special category of data which is a component's state.

If the state variable i being updated, component is being rerendered and the new html is being placed in it's place

# Lifecycle events

The component has lifyccle events that we can attach a code to. The events for now are:
- mount - event fired when komponent is being mount to the DOM
- render - fires when component is rendered

# Routing and SSG

For creating subpages with subocomponents, use following syntas:

```
component App {
    route {
        "/": "pages/main/Main.xs",
        "/about": "pages/about/About.xs",
        "/search": "pages/search/Search.xs",
    }

    return <main>{$route.render()}</main>
}
```

This is one way. This approach will load the first component in the specified file and use it as a subpage.
There is also possibility to speciy the component directly in the form of XSDom instead of always providing it's path.

```
import { About } from "./pages/about/About.xs";
import { Main" from "./pages/main/Main.xs";

component Appmixed {
    route {
        "/": <Main />,
        "/article/:id": "pages/article/Article.xs",
        "/about": <About />,
        "/search": "pages/search/Search.xs",
    }

    return <main>{$route.render()}</main>

}

```

The third way is more automatic and rely on the naming of files, which is something that developer
needs to mantain, but can be very easy to setup once and make it work a little magically.

It is also 

```
component AppScanner {
    route "./pages/**/*" default "./pages/main/Main.xs";

    return <main>{$route.render()}</main>
}

```

When routing is used, all the pages are prerendered at the backend, providing SSG like solution.
Functionality like state updating and rerendering is being translated to js. Subpages are
in form of chunks, when it comes to js and css.

When clicked, even if it will cause some damage, it is still more reliable than a manual code
or event waiting.

## Global keys

There are couple of globaly available words, which gives as a special abilities and easier control of the flow.
Here is the list of basic  global keys:

* $route - current route with properties like `path`, `params', `domain`, `protocol`, `port`
* $user - in the early version this property has not many usage cases, but it got properties like `ip`, `browser`, `language`.
