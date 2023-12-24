When expanding a macro's body, the ts-macros transformer knows which values are literals (strings, numbers, arrays, objects, etc.), and so it can **reduce** the expanded code in some ways.

In the example below, we know that `numA` is 5 and `numB` is 10, so instead of expanding the code to `5 + 10`, we directly expand it to the produced value, which is `15`.

```ts --Macro
function $add(numA: number, numB: number) : number {
    return numA + numB;
}
```
```ts --Call
$add!(5, 10);
```
```ts --Result
15
```

## Logic

If the condition of an if statement / ternary expression is a literal, then the entire condition will be removed and only the resulting code will be expanded.

```ts --Macro
function $log(multiply: boolean, number: number) {
    console.log(multiply ? number * 2 : number);
}

// If version
function $log(multiply: boolean, number: number) {
    if (multiply) console.log(number * 2);
    else console.log(number);
}
```
```ts --Call
$log!(false, 10);
$log!(true, 15);
```
```ts --Result
console.log(10);
console.log(30);
```

## Object / Array access

Object access expressions get replaced with the value if the accessed object is a literal. You can prevent this by wrapping the object / array in paranthesis.

```ts --Macro
function $add(param1: {
    user: { name: string }
}, arr: [number, string]) {
    return param1.user.name + arr[0] + arr[1];
}
```
```ts --Call
$add!({
    user: { name: "Google" }
}, [22, "Feud"]);
```
```js --Result
"Google22Feud";
```

## Spread expression

You can concat array literals with the spread syntax, like you do in regular javascript:

```ts --Macro
function $concatArrayLiterals(a: Array<number>, b: Array<number>) : Array<number> {
    return [...a, ...b];
}
```
```ts --Call
$concatArrayLiterals!([1, 2, 3], [4, 5, 6]);
```
```ts --Result
[1, 2, 3, 4, 5, 6];
```