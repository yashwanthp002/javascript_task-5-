// Task 1 — Spread Operator
let frontEnd = ["HTML","CSS"];
let backEnd = ["Node","MongoDB"];

let merged = [...frontEnd, ...backEnd];
console.log(merged);



// Task 2 — Copy Array
let original = [1,2,3];

let copy = [...original];
copy.push(4);

console.log("Original:", original);
console.log("Copy:", copy);


//  Task 3 — Object Merge
let student1 = { name: "Rahul" };
let student2 = { role: "Developer" };

let result = {...student1, ...student2};
console.log(result);


//  Task 4 — Rest Operator
function total(a, b, ...rest) {
  console.log("a:", a);
  console.log("b:", b);
  console.log("rest:", rest);
  console.log("count:", rest.length);
}

total(1,2,3,4,5,6,7,8);
 Destructuring Tasks


//  Task 5 — Array Destructuring
let colors = ["red","green","blue","yellow"];

let [c1, c2, c3, c4] = colors;
console.log(c3); // blue


// Task 6 — Nested Array Destructuring
let data = [1,[2,[3,[4]]]];

let [a,[b,[c,[d]]]] = data;
console.log(a, b, c, d);


// Task 7 — Object Destructuring
let mobile = {
  brand : "Samsung",
  price : 20000,
  color : "black"
};

let {brand, color} = mobile;
console.log(brand, color);

Array Manipulation
// Task 8 — push() & pop()
let numbers = [1,2,3];

numbers.push(4,5,6);
numbers.pop();

console.log(numbers);



//    Task 9 — shift() & unshift()
let fruits = ["banana","orange"];

fruits.unshift("apple");
fruits.shift();

console.log(fruits);



// Task 10 — splice()
let arr = [1,2,30,40,5,6];

arr.splice(2,2,3,4);
console.log(arr);


// Task 11 — concat()
let a = [1,2];
let b = [3,4];

let result = a.concat(b,5,6);
console.log(result);

//  Task 12 — slice()
let marks = [10,20,30,40,50,60];

let res = marks.slice(2,5);
console.log(res);


// Task 13 — flat()
let nest = [1,[2,[3,[4,[5]]]]];

let flatArr = nest.flat(Infinity);
console.log(flatArr);

//  Task 14 — fill()
let arr = [1,2,3,4,5];

arr.fill("done",3);
console.log(arr);


//  Task 15 — includes()
let values = [10,20,30,40];

console.log(values.includes(20));  
console.log(values.includes(100)); 


//  Task 16 — indexOf()
let arr = [1,2,3,4,3,2];

console.log(arr.indexOf(3));
console.log(arr.indexOf(2));


//  Task 17 — lastIndexOf()
let arr = [1,2,3,4,3,2];

console.log(arr.lastIndexOf(3));
console.log(arr.lastIndexOf(2));


// Task 18 — sort()
let nums = [100,2,55,1,9];

console.log(nums.sort()); // wrong

nums.sort((a,b) => a - b);
console.log(nums); // correct


//  Task 19 — reverse()
let letters = ["a","b","c","d"];

letters.reverse();
console.log(letters);


// Task 20 — Student Management
let students = ["Rahul","Ajay","Kumar"];

students.push("Ravi");
students.splice(1,1);
students[1] = "Arjun";
students.reverse();

console.log(students);

//  Task 21 — Shopping Cart
let cart = ["Shoes","Watch","Phone"];

cart.push("Laptop");
cart.splice(cart.indexOf("Watch"),1);

console.log(cart.includes("Phone"));
console.log(cart.length);

//  Task 22 — Employee Database
let employee = {
  name : "Naveen",
  role : "Web Developer",
  salary : "5LPA"
};

let {name, role, salary} = employee;

let copy = {...employee};
copy.salary = "8LPA";

console.log(employee);
console.log(copy);



//  Task 23 — Custom Function
function company(name, ...skills) {
  console.log("Name:", name);
  console.log("Skills:", skills);
  console.log("Count:", skills.length);
}

company("Naveen","HTML","CSS","JS","React");



//  Task 24 — Array Analyzer
let data = [1,2,3,4,5,6,7,8,9,10];

let firstFive = data.slice(0,5);
data.reverse();

console.log(firstFive);
console.log(data.includes(7));
console.log(data.indexOf(10));



//  Task 25 — Complete Challenge
let users = [
  {name:"Rahul",role:"Developer"},
  {name:"Ajay",role:"Designer"},
  {name:"Kumar",role:"Tester"}
];

users.push({name:"Ravi", role:"Manager"});
users.pop();

let newUsers = [{name:"Sita", role:"HR"}];

let merged = [...users, ...newUsers];

let names = merged.map(user => user.name);

merged.reverse();

console.log(names);
console.log(merged);
