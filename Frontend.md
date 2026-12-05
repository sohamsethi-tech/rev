let arr=[1,2,3,4,5];
let ans=arr.map((n)=>{ isme teri 2 brackets aati h pehle to arrow function wali doosri teri tu kuch bhi var assign kr skta h seedhi baat 
return n*2 yaha tera kya aayega jo bhi tune krna h usko return bhi karega na chutiye
});
// ye h map ka kaam bc bas

////////////////////////////////////////////////////////////////////////////////////

aab aaja filter per 
filter me kya h condition ke basis per return hota h 
let arr=[1,2,3,4,5,6,7,8,9];
let res=arr.filter((a)=>{
    return a>=2;
});
console.log(res);
////////////////////////////////////////////////////////////////////////////////////

aab aaja reduce per 
let arr=[1,2,3,4,5];
let ans=arr.reduce((total,current)=>{
return total+current
},0) ye jo tune diya h na 0 vo tune initiallize hi kari h total ki value samjhgya na aur jo tera current h vo to point hi current value per kar raha h

Concept	React	React Native
JavaScript	Same	Same
Components	Same concept	Same concept
Props	Same	Same
useState	Same	Same
useEffect	Same	Same
useContext	Same	Same
Custom Hooks	Same	Same
API integration	Same concepts	Same concepts ye sab same h react aur react native ye to terko pta hi h 

/////////////////////////////////////////////////////////////////////////////////////////

aab aaja kya diff h usper bhai mere simple h theek h jese react me tera kya hota h container <div> hota h react native me container hota h <View> aab text react me <p> <span> <h1-8> aur ye hi react native me hota h <Text> ,, react me button simple <button> se hota h react native me tera <Pressable> ke naam se hota h 

/////////////////////////

aab badhta hu aage react per aaja bc 
react me tu jsx kya hota h jsx javascript + xml hota h ye mtlb html aur js support kr deta h react me aur agar jsx ni lagana to iska aata h 

import React from "react";

function App() {
    return React.createElement(
        "h1",
        null,
        "Hello Soham!"
    );
}

export default App;
ese code createElemt se create hota h
aab jsx me js likhte kese h kuch ni {} curly braces lagadi jaha tune wah teri js hogi 

////////////////////
like
function App(){
    const name="Soham Sethi";
    const age= 19;
    return (
        <div>
            <h1>Hello {name}</h1> yaha se aayega Hello Soham Sethi
            <p>My age is {age}</p>  
            <p>Next year I will be {age + 1}</p>
        </div>
    );
}

export default App;


rule in jsx me html me tera kya hota h <div class="container"></div>  theek h ye tera hota h html me aab tera react me hoga <div className="container"></div> bas kuch ni className lagate h hum className="container" kyu likhte hain?
Taaki hum CSS ke through us particular div ko style kar sakein theek h samjhaaa
/////////

aab aa jate h components wagrah per 

component ek reusable peice of ui hota h jise hum baar baar use kr skte h

ek website banani h humne theek h aab tune components ka kaam dekh

function App(){
    return(
        <div>
         <h1>Shoes</h1>
            <p>Price: ₹2000</p>

            <h1>Watch</h1>
            <p>Price: ₹3000</p>

            <h1>Phone</h1>
            <p>Price: ₹20000</p>
        </div>
    )
}


aab ye to teri kya ho gyi simple declatrion tune har object uthaya ek ek krke likha bc ye to bahot lamba ho jayega

iske liye with components dekh aab:
function hi(){
    return(
        h2>Product Name</h2>
            <p>Product Price</p>
        </div>
    )
}
function hey(){
    return(
        <div>
        <hi>
        <hi> aab idhar hi tera product card ban jayega theek h na samjh gya 
        <hi>
         </div>
    )
}
aaaab tune agar import krna h function koi to kya karega like
import Navbar from "./components/Navbar";
import Footer from "./components/Footer";
function hi(){
    return(
        <Navbar />
        aur fir ese hi aayega <Footer /> bhi

    )
}
///parent aur child ka system soda dekhte h aab
function Child(){
    return <h2>I m Soham Sethi</h2>

}
function Parent(){
    return(
        <h1>I m Dinesh Sethi </h1>
        <Child />
    )
}

what does export default do?
=> default export provide krta h
component composition means multiple components combine krna

props ke hota h parent se data recieve krna aab isko practically dekhte h
===>State kya hoti hai?
.......State ek aisa data hai jo component ke andar store hota hai aur change hone par UI ko update karta hai

import {useState} from "react"
function App(){ /// ye tera component h 
    const [count,setCount]=useState(0);  /////// yaha tera count kya hoga current state value hogi aur setCount kya hoga tera state update krne wala function theek hh
    return(
        <>
        <h1>Count:{count}</h1>
        <button onClick={()=>{
            setCount{count+1}
        }>
        Increase
        </button>
        </>
    )

}
function handleClick(){
    handleClick() is the function that executes when the event occurs.



onClick is the event handler.



{handleClick} passes the function to React.
}

function App(){
    const[count,setCount]=useState(0);

    function handleClick(){
        setCount(count+1);
    }
    return (
    <div>
      <h1>{count}</h1>

      <button onClick={handleClick}>
        Increase
      </button>
    </div>
  );
}

function handleClick(){
    alert("hi");
}
<button onClick=()=>{
handleClick
}> hi  </button>


///// 

conditional rendering means displaying different ui elements depending on the condition .....


function App(){
    const isLoggedIn=true;
    if(isLoggedIn){
        ///what u waanna return u can like return( whatever u wwannna write here)
    }
}


function App(){
    const isLogIn=true;
    return(
        <>
        {isLogIn?<h1>Dashboard</h1>:<h1>Login </h1>}
        </>
    )
}

function App() {

  const students = [
    { id: 1, name: "Soham", age: 20 },
    { id: 2, name: "Rahul", age: 21 },
    { id: 3, name: "Aman", age: 22 }
  ];

  return (
    <div>
      {students.map((student) => (
        <div key={student.id}>
          <h2>{student.name}</h2>
          <p>{student.age}</p>
        </div>
      ))}
    </div>
  );
}

export default App;     //// see this code



//////useRef in react native react wala to maine copy per likha h sab samjhh aa rha h bhaiiiiii
import React, { useRef } from "react";

import {
  View,
  TextInput,
  Button
} from "react-native";

function App() {

  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  function handleClear() {
    inputRef.current.clear();
  }

  return (
    <View>
      <TextInput
        ref={inputRef}
        placeholder="Enter your name"
      />

      <Button
        title="Focus Input"
        onPress={handleFocus}
      />

      <Button
        title="Clear Input"
        onPress={handleClear}
      />
    </View>
  );
}

export default App;







////// without using UseMemo........
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  function expensiveCalculation(num) {
    console.log("Calculating...");

    let result = 0;

    for (let i = 0; i < 100000000; i++) {
      result += num;
    }

    return result;
  }

  const result = expensiveCalculation(count);

  return (
    <div>
      <h2>Count: {count}</h2>
      <h2>Result: {result}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter name"
      />
    </div>
  );
}      ye without UseMemo hhhh thheeek hhh




///// aab aaja with UseMemo.......
import { useState, useMemo } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  function expensiveCalculation(num) {
    console.log("Calculating...");

    let result = 0;

    for (let i = 0; i < 100000000; i++) {
      result += num;
    }

    return result;
  }

  const result = useMemo(() => {
    return expensiveCalculation(count);
  }, [count]);

  return (
    <div>
      <h2>Count: {count}</h2>
      <h2>Result: {result}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter name"
      />
    </div>
  );
} aabbbb yyeeee dono bhi samjhhhh to aaye ni butttt aabhi room per jaake samjhege thak gya huuu bahottt
\\\\\\\\\\\\\\\\
Now:
- When name changes, the component renders again.
- count hasn't changed.
- React reuses the previously calculated result.
- When count changes, React recalculates the result.
Without useMemo
- Count changes → Calculation runs.
- Name changes → Calculation runs again.
- Unrelated state changes → Calculation runs again.

With useMemo([count])
- Count changes → Calculation runs.
- Name changes → Cached result is reused.
- Unrelated state changes → Cached result is reused.
5. useMemo vs useCallback
This is a very popular React interview question.

Both are used for memoization, but they memoize different things.
useMemo
Memoizes a calculated value.
const result = useMemo(() => {
  return a + b;
}, [a, b]);
Here, result is the calculated value.
useCallback
Memoizes a function reference.
const handleClick = useCallback(() => {
  console.log("Button clicked");
}, []);
Here, handleClick is the memoized function.
useMemo	useCallback
Caches a value	Caches a function
Returns calculation result	Returns function
Useful for expensive calculations	Useful for stable function references
Remember this shortcut:
useMemo(() => calculate(), [dependency]);
useCallback(() => handleClick(), [dependency]);
We'll cover useCallback properly in Topic 22.
6. Does useMemo stop component re-rendering?
Important interview concept
No!

useMemo does not prevent the component from rendering.

It only helps avoid recalculating a memoized value when dependencies haven't changed.

For example:
const result = useMemo(() => {
  return count * 100;
}, [count]);
If name changes, the component still renders again. Only the calculation result is reused.

To memoize a component, React provides React.memo, which we'll study in Topic 29.
7. useMemo in React Native
The logic is exactly the same.

For example, imagine filtering a list of products in your Expo application.
import React, { useState, useMemo } from "react";

import {
  View,
  Text,
  TextInput
} from "react-native";

const products = [
  { id: 1, name: "Laptop", price: 50000 },
  { id: 2, name: "Phone", price: 20000 },
  { id: 3, name: "Headphones", price: 1500 },
  { id: 4, name: "Keyboard", price: 800 }
];

function App() {

  const [price, setPrice] = useState("20000");

  const filteredProducts = useMemo(() => {

    return products.filter(
      product => product.price <= Number(price)
    );

  }, [price]);

  return (
    <View>

      <TextInput
        value={price}
        onChangeText={setPrice}
        keyboardType="numeric"
        placeholder="Enter maximum price"
      />

      {filteredProducts.map(product => (
        <Text key={product.id}>
          {product.name} - ₹{product.price}
        </Text>
      ))}

    </View>
  );
}

export default App;
The difference is mainly UI-related:
- React.js uses input, div, p.
- React Native uses TextInput, View, Text.
- React Native uses onChangeText instead of the web's onChange.
8. When should you use useMemo?
Use it when:
- A calculation is genuinely expensive.
- Filtering or sorting a large dataset is costly.
- You need to maintain a stable object or array reference for a memoized child or another optimization.
- Profiling shows repeated calculations are causing performance problems.
Avoid using it for every variable.

For example, this doesn't need useMemo:
const total = price + tax;
It's a simple calculation. Memoizing it would add unnecessary complexity.

Also remember: useMemo is a performance optimization, not a guarantee that React will preserve the cached value forever. Your code should remain correct even if React recalculates it.
9. Interview questions
1. What is memoization?
2. What is useMemo?
3. What does useMemo return?
4. What is the purpose of the dependency array?
5. Does useMemo prevent component re-rendering?
6. What is the difference between useMemo and useCallback?
7. Can we use useMemo for filtering and sorting?
8. Should we use useMemo for every calculation?
9. What happens when a dependency changes?
10. What is the difference between useMemo and React.memo?
10. Coding challenge
Build a product filtering application.

Requirements:
- Create an array of 10 products.
- Each product should have id, name and price.
- Add a maximum-price input.
- Display products below the entered price.
- Use useMemo to memoize the filtered products.
- Add another input for the user's name.
- Typing the user's name should not cause the filtering calculation to run again.
////////////////////\\\\\\\\\\\\\\\\\\\\\///////////\\\\\\\\\\\\\///////////\\\\\\\\\\\\\\

useCallBack.....
import { useState, useCallback } from "react";

function Child({ onClick }) {

  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
}

function App() {

  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Hello");
  }, []);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}

export default App;

//////////////////////////\\\\\\\\\\\\\\\\\\/////////////

what is react memo??//
1. What is React.memo()?
React.memo() is a higher-order component (HOC) that prevents a functional component from re-rendering when its props have not changed.

Simple language mein:

React.memo checks props. If props are the same, React can skip re-rendering that child component.
2. Without React.memo()

import React, { useState } from "react";

function Child({ name }) {

  console.log("Child Rendered");

  return <h2>Hello {name}</h2>;
}

function App() {

  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <Child name="Soham" />
    </>
  );
}

export default App;


with react memo???
import React, { useState } from "react";

const Child = React.memo(function Child({ name }) {

  console.log("Child Rendered");

  return <h2>Hello {name}</h2>;
});

function App() {

  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <Child name="Soham" />
    </>
  );
}

export default App;


5. useCallback + React.memo
Let's combine both.

import { useState, useCallback, memo } from "react";

const Child = memo(function Child({ onClick }) {

  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
});

function App() {

  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Hello");
  }, []);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}

export default App;



//////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\

useCallback → Function ka same reference maintain karega.



React.memo → Same props hone par Child ko re-render hone se bachayega.



////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\\



Custom Hoooooookkkkkksssssss .........
6. Important rules of Custom Hooks
1. Always start the name with use.
2. Call custom hooks at the top level of a React component or another custom hook.
3. Don't call hooks inside loops, conditions or event handlers.
4. Custom hooks share logic, not automatically state.
5. They must follow the Rules of Hooks.

baaki aa gya h samjh bkl



///////////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\
UseTransition kya krta h bc ye krta h mark kar deta h nonnnnnnn urgeenttttttttt
samjhhahahahahhahahaha
import { useState, useTransition } from "react";

function App() {
    const [input, setInput] = useState("");
    const [search, setSearch] = useState("");
    const [isPending, startTransition] = useTransition();

    function handleChange(e) {
        const value = e.target.value;

        setInput(value);

        startTransition(() => {
            setSearch(value);
        });
    }

    return (
        <div>
            <input
                value={input}
                onChange={handleChange}
                placeholder="Search products"
            />

            {isPending && <p>Updating results...</p>}

            <ProductList search={search} />
        </div>
    );
}   yyeeeyeeyeyey ek codeeee likhahaha h isme setSearch aur searching per lagaya h humne ye UseTransition to tera bc vo non urgent per h to vo late hoga load thoda 





dekh aaab sinnn meri bkl :::::::::........======>>>>>>{{{{{{{{
  Haan bhai, sahi samjha 👍 Bas thoda sa fine-tune kar deta hoon.

Tera code kya kar raha hai:

setInput(value) urgent hai, isliye input box turant update hota hai aur typing smooth rehti hai.
startTransition(() => setSearch(value)) non-urgent hai, toh React bolta hai "pehle typing sambhaal leta hoon, list baad mein render karunga."
isPending tab tak true rehta hai jab tak woh non-urgent render poora nahi hota. Isliye "Updating results..." dikhta hai.

Ek chhota correction: woh "late load" nahi hota, aur koi fixed delay ya timer bhi nahi lagta. Asli baat yeh hai ki transition wala render interruptible hota hai:

Tu "a" type karta hai → React ProductList render karna shuru karta hai.
Beech mein tu "ab" type kar deta hai → React purana adhoora render chhod deta hai aur seedha "ab" wala karta hai.

Matlab beech ki bekaar renders skip ho jaati hain aur input kabhi atakta nahi. Agar machine fast hai toh list lagbhag turant hi update ho jaayegi. Fark sirf tab dikhta hai jab ProductList heavy ho.

Ek line mein: useTransition = "yeh update kam zaroori hai, pehle urgent kaam (typing) karo, aur zarurat pade toh isko beech mein rok do."   ye hota h samjha zaroorat padhne per chod dene ka aaaaaaaaaa

}}}}}}}}






/////////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\React memmooooo
4. Important: React.memo does NOT prevent every re-render
This is where many developers get confused.

React.memo only helps with parent-driven re-renders when props remain unchanged.

A memoized component can still re-render when:
1. Its own state changes.
2. A context it consumes changes.
3. Its props change.
4. React decides to render it for other internal reasons.

ye hota h example ke liye const Child = React.memo(function Child({ name }) {
    const [count, setCount] = useState(0);

    console.log("Child rendered");

    return (
        <div>
            <h2>{name}</h2>

            <button onClick={() => setCount(count + 1)}>
                {count}
            </button>
        </div>
    );
});


Lazy Loading in React
1. First, understand the problem
Imagine you're building an e-commerce website.

Your application has:
- Home page
- Login page
- Dashboard
- Admin panel
- Product details
- User profile
- Analytics
Suppose a user opens your website.

Does the user need all these components immediately?
nooooooo
that's why wee use lazy loading u know it's very useful 
import React, { lazy } from "react";

const Dashboard = lazy(() => import("./Dashboard")); ye ysntax h iskaaaa/////\\\\\\\


aab hum isko suspense me wrap up krte h kyu krte h 

import React, { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
    return (
        <div>
            <h1>My Application</h1>

            <Suspense fallback={<h2>Loading Dashboard...</h2>}>
                <Dashboard />
            </Suspense>
        </div>
    );
}

export default App;

isliye krte h jab lazy loading lagate h na hum to uska javascript module aabhi tak downloaded ni hota 
///////////////////////\\\\\\\\\\\\\\\\\\\\\\\\
So what should the user see while waiting?

That's why we use Suspense.
<Suspense fallback={<h2>Loading...</h2>}>
    <Dashboard />
</Suspense>
/////////////////\\\\\\\\\\\\\\\\\\\\\\
6. Lazy Loading with React Router
This is one of the most common real-world use cases.

Imagine your application has multiple pages.


///////\\\\\\import React, { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Profile = lazy(() => import("./pages/Profile"));

function App() {
    return (
        <BrowserRouter>
            <Suspense fallback={<h2>Loading Page...</h2>}>

                <Routes>
                    <Route path="/" element={<Home />} />

                    <Route path="/dashboard" element={<Dashboard />} />

                    <Route path="/profile" element={<Profile />} />
                </Routes>

            </Suspense>
        </BrowserRouter>
    );
}

export default App;


///////////////\\\\\\\\\\\\\\\\\\\\\\\\\\
8. Lazy Loading vs Normal Import
Normal import	         Lazy loading
Static import	         Dynamic import
Module included in its normal loading chunk        	Can be placed in a separate chunk
Loaded as part of the normal module loading process           	Loaded when the lazy component is first rendered
No Suspense required for the import	Suspense boundary handles loading UI

4. Is Suspense only for lazy loading?
No! This is where things get interesting.

Suspense can also support data-loading workflows when the data source is integrated with React Suspense.

import { Suspense, use } from "react";

function UserProfile({ userPromise }) {
  const user = use(userPromise);

  return <h2>{user.name}</h2>;
}

function App({ userPromise }) {
  return (
    <Suspense fallback={<p>Loading user...</p>}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  );
}

///////////////////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\Errrrororrrr Boundariessssssssss
Error Boundary ka code kaise likhte hain?
Important: React mein traditionally Error Boundaries ko Class Components ke through implement kiya jaata hai.

Example:
import React from "react";

class ErrorBoundary extends React.Component {

    constructor(props) {
        super(props);

        this.state = {
            hasError: false
        };
    }

    static getDerivedStateFromError(error) {
        return {
            hasError: true
        };
    }

    render() {

        if (this.state.hasError) {
            return <h2>Something went wrong!</h2>;
        }

        return this.props.children;
    }
}

export default ErrorBoundary;


Ab is code ko samajh:

1. hasError
this.state = {
    hasError: false
};


Initially error nahi hai, isliye false.

2. getDerivedStateFromError()
static getDerivedStateFromError(error) {
    return {
        hasError: true
    };
}


Jaise hi child component mein catchable error aata hai, React is method ko call karta hai aur state true ho jaati hai.

3. render()
if (this.state.hasError) {
    return <h2>Something went wrong!</h2>;
}


Agar error hai toh fallback UI show karo.

Otherwise:
return this.props.children;


Child components normally render karo.
4. Isko App mein use kaise karenge?
function App() {

    return (
        <div>

            <h1>My Website</h1>

            <ErrorBoundary>
                <Products />
            </ErrorBoundary>

        </div>
    );
}


Yahan Products ke andar error aaya toh ErrorBoundary fallback UI show karegi.
5. Important interview points
Question	Answer
What are Error Boundaries?	Components that catch errors in child component trees
Why use them?	To prevent the entire UI from crashing
How are they traditionally implemented?	Class Components
Which method updates error state?	getDerivedStateFromError()
Which method can log errors?	componentDidCatch()



////////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\aahbhbuiiii na ye samjh ni aaara merko ye last me dekhege theek 


for portalllllll first is what is portlal portal is a featuere of react that lets u render the component into the different dom model outside its normal parent dom 
hierarchy

samjhhahahahahah kahi bhi render kr skta h tu apna child component theek h 

import { createPortal } from "react-dom";

Syntax for portallllllllll=>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
function Modal() {
  return createPortal(
    <h1>Hello! I am a Modal</h1>,
    document.getElementById("modal-root")
  );
}

export default Modal;  ye h iska basic syntaxxxxxxxx 



createPortal(
  WHAT_TO_RENDER,
  WHERE_TO_RENDER
);     ye to hume hi btana padega theekew see 


import { createPortal } from "react-dom";

function Modal() {
  return createPortal(
    <button onClick={() => console.log("Modal clicked")}>
      Click Me
    </button>,
    document.getElementById("modal-root")
  );
}

function App() {
  return (
    <div onClick={() => console.log("Parent clicked")}>
      <h1>My App</h1>
      <Modal />
    </div>
  );
}

