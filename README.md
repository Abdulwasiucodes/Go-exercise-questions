
---

## Level 2

### `retainfirsthalf`
**Instructions:** Write a function called `RetainFirstHalf()` that takes a `string` as an argument and returns the first half of this `string`.
- If the length of the `string` is odd, round it down.
- If the `string` is empty, return an empty string.
- If the `string` length is equal to one, return the string.

**Expected function:**
```go
func RetainFirstHalf(str string) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Println(piscine.RetainFirstHalf("This is the 1st halfThis is the 2nd half"))
	fmt.Println(piscine.RetainFirstHalf("A"))
	fmt.Println(piscine.RetainFirstHalf(""))
	fmt.Println(piscine.RetainFirstHalf("Hello World"))
}
```
**Output:**
```
This is the 1st half
A

Hello
```

---

## Level 3

### `cameltosnakecase`
**Instructions:** Write a function that converts a `string` from `camelCase` to `snake_case`.
- If the `string` is empty, return an empty `string`.
- If the `string` is not `camelCase`, return the `string` unchanged.
- If the `string` is `camelCase`, return the `snake_case` version of the `string`.

Accepted camelCase variants: `lowerCamelCase`, `UpperCamelCase`.

Rules for camelCase:
- The word does not end on a capitalized letter (CamelCasE).
- No two capitalized letters shall follow directly each other (CamelCAse).
- Numbers or punctuation are not allowed in the word anywhere (camelCase1).

**Expected function:**
```go
func CamelToSnakeCase(s string) string{

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println(CamelToSnakeCase("HelloWorld"))
	fmt.Println(CamelToSnakeCase("helloWorld"))
	fmt.Println(CamelToSnakeCase("camelCase"))
	fmt.Println(CamelToSnakeCase("CAMELtoSnackCASE"))
	fmt.Println(CamelToSnakeCase("camelToSnakeCase"))
	fmt.Println(CamelToSnakeCase("hey2"))
}
```
**Output:**
```
Hello_World
hello_World
camel_Case
CAMELtoSnackCASE
camel_To_Snake_Case
hey2
```

---

## Level 4

### `findprevprime`
**Instructions:** Write a function that returns the first prime number that is equal or inferior to the `int` passed as parameter. If there are no primes inferior to the `int` passed as parameter the function should return 0.

**Expected function:**
```go
func FindPrevPrime(nb int) int {

}
```

**Usage:**
```go
package main

import "fmt"

func main() {
	fmt.Println(FindPrevPrime(5))
	fmt.Println(FindPrevPrime(4))
}
```
**Output:**
```
5
3
```

---

### `fromto`
**Instructions:** Write a function that takes two `integers` and returns a `string` showing the range of numbers from the first to the second.
- The numbers must be separated by a comma and a space.
- If any of the arguments is bigger than `99` or less than `0`, the function returns `Invalid` followed by a newline `\n`.
- Prepend a `0` to any number that is less than `10`.
- Add a new line `\n` at the end of the `string`.

**Expected function:**
```go
func FromTo(from int, to int) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Print(piscine.FromTo(1, 10))
	fmt.Print(piscine.FromTo(10, 1))
	fmt.Print(piscine.FromTo(10, 10))
	fmt.Print(piscine.FromTo(100, 10))
}
```
**Output:**
```
01, 02, 03, 04, 05, 06, 07, 08, 09, 10
10, 09, 08, 07, 06, 05, 04, 03, 02, 01
10
Invalid
```

---

### `iscapitalized`
**Instructions:** Write a function `IsCapitalized()` that takes a `string` as an argument and returns `true` if each word in the `string` begins with either an uppercase letter or a non-alphabetic character.
- If any of the words begin with a lowercase letter return `false`.
- If the `string` is empty return `false`.

**Expected function:**
```go
func IsCapitalized(s string) bool {

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println(IsCapitalized("Hello! How are you?"))
	fmt.Println(IsCapitalized("Hello How Are You"))
	fmt.Println(IsCapitalized("Whats 4this 100K?"))
	fmt.Println(IsCapitalized("Whatsthis4"))
	fmt.Println(IsCapitalized("!!!!Whatsthis4"))
	fmt.Println(IsCapitalized(""))
}
```
**Output:**
```
false
true
true
true
true
false
```

---

### `itoa`
**Instructions:** Write a function that simulates the behavior of the `Itoa` function in Go. `Itoa` transforms a number represented as an `int` in a number represented as a `string`. For this exercise the handling of the signs + or - **does have** to be taken into account.

**Expected function:**
```go
func Itoa(n int) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Println(piscine.Itoa(12345))
	fmt.Println(piscine.Itoa(0))
	fmt.Println(piscine.Itoa(-1234))
	fmt.Println(piscine.Itoa(987654321))
}
```
**Output:**
```
12345
0
-1234
987654321
```

---

### `printmemory`
**Instructions:** Write a function that takes `(arr [10]byte)`, and displays the memory as in the example. After displaying the memory the function must display all the ASCII graphic characters. The non printable characters must be replaced by a dot. The ASCII graphic characters are any characters intended to be written, printed, or otherwise displayed in a form that can be read by humans, present on the ASCII encoding.

**Expected function:**
```go
func PrintMemory(arr [10]byte) {

}
```

**Usage:**
```go
package main

import "piscine"

func main() {
	piscine.PrintMemory([10]byte{'h', 'e', 'l', 'l', 'o', 16, 21, '*'})
}
```
**Output:**
```
68 65 6c 6c
6f 10 15 2a
00 00
hello..*..
```

---

### `printrevcomb`
**Instructions:** Write a program that prints in descending order on a single line all unique combinations of three different digits so that the first digit is greater than the second and the second is greater than the third. These combinations are separated by a comma and a space.

`999` or `000` are not valid combinations because the digits are not different. `789` should not be shown because the first digit is not greater than the second.

**Output:**
```
987, 986, 985, 984, 983, 982, 981, 980, 976, ..., 310, 210
```

---

### `thirdtimeisacharm`
**Instructions:** Write a function `ThirdTimeIsACharm()` that takes a `string` as an argument and returns another `string` with every third character.
- Return the output followed by a newline `\n`.
- If the `string` is empty, return a newline `\n`.
- If there is no third character, return a newline `\n`.

**Expected function:**
```go
func ThirdTimeIsACharm(str string) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Print(ThirdTimeIsACharm("123456789"))
	fmt.Print(ThirdTimeIsACharm(""))
	fmt.Print(ThirdTimeIsACharm("a b c d e f"))
	fmt.Print(ThirdTimeIsACharm("12"))
}
```
**Output:**
```
369

b e

```

---

### `weareunique`
**Instructions:** Write a function that takes two `strings`'s and returns the number of characters that are not included in both, without repeating characters.
- If there is no unique characters return `0`.
- If both strings are empty return `-1`.

**Expected function:**
```go
func WeAreUnique(str1 , str2 string) int {

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println(WeAreUnique("foo", "boo"))
	fmt.Println(WeAreUnique("", ""))
	fmt.Println(WeAreUnique("abc", "def"))
}
```
**Output:**
```
2
-1
6
```

---

### `zipstring`
**Instructions:** Write a function that takes a `string` and returns a new `string` that replaces every character with the number of duplicates and the character itself, deleting the extra duplications. The letters are from the latin alphabet list only. Any other character, symbols, shall not be tested.

**Expected function:**
```go
func ZipString(s string) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println(ZipString("YouuungFellllas"))
	fmt.Println(ZipString("Thee quuick browwn fox juumps over the laaazy dog"))
	fmt.Println(ZipString("Helloo Therre!"))
}
```
**Output:**
```
1Y1o3u1n1g1F1e4l1a1s
1T1h2e1 1q2u1i1c1k1 1b1r1o2w1n1 1f1o1x1 1j2u1m1p1s1 1o1v1e1r1 1t1h1e1 1l3a1z1y1 1d1o1g
1H1e2l2o1 1T1h1e2r1e1!
```

---

## Level 5

### `addprimesum`
**Instructions:** Write a program that takes a positive integer as argument and displays the sum of all prime numbers inferior or equal to it followed by a newline (`'\n'`).
- If the number of arguments is different from 1, or if the argument is not a positive number, the program displays `0` followed by a newline.

**Usage:**
```
$ go run . 5
10
$ go run . 7
17
$ go run . -2
0
$ go run . 0
0
$ go run .
0
$ go run . 5 7
0
```

---

### `canjump`
**Instructions:** Given an array of non-negative integers representing the number of steps you can take forward from each position, implement the function `CanJump()` which takes a slice of unsigned integers `[]uint` as input and returns a `boolean` value. This function should determine if it's possible to reach and stay at the last index of the array starting from the first index, based on the steps you need to advance.
- Each value represents the exact number of steps you must take forward from that position.
- The function should return `true` if it's possible to reach and stay at the last index without stepping out of the array, and `false` otherwise.
- If the input has only one element, that is the last position in the array so the function will return `true` but if the array is empty it returns `false`.

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	input1 := []uint{2, 3, 1, 1, 4}
	fmt.Println(piscine.CanJump(input1))

	input2 := []uint{3, 2, 1, 0, 4}
	fmt.Println(piscine.CanJump(input2))

	input3 := []uint{0}
	fmt.Println(piscine.CanJump(input3))
}
```
**Output:**
```
true
false
true
```

---

### `chunk`
**Instructions:** Write a function called `Chunk` that receives as parameters a slice, `slice []int`, and a number `size int`. The goal of this function is to chunk a slice into many sub slices where each sub slice has the length of `size`.
- If the `size` is `0` it should print a newline (`'\n'`).

**Expected function:**
```go
func Chunk(slice []int, size int) {

}
```

**Usage:**
```go
package main

func main() {
	Chunk([]int{}, 10)
	Chunk([]int{0, 1, 2, 3, 4, 5, 6, 7}, 0)
	Chunk([]int{0, 1, 2, 3, 4, 5, 6, 7}, 3)
	Chunk([]int{0, 1, 2, 3, 4, 5, 6, 7}, 5)
	Chunk([]int{0, 1, 2, 3, 4, 5, 6, 7}, 4)
}
```
**Output:**
```
[]

[[0 1 2] [3 4 5] [6 7]]
[[0 1 2 3 4] [5 6 7]]
[[0 1 2 3] [4 5 6 7]]
```

---

### `concatalternate`
**Instructions:** Write a function `ConcatAlternate()` that receives two slices of an `int` as arguments and returns a new slice with the result of the alternated values of each slice.
- The input slices can be of different lengths.
- The new slice should start with an element of the largest slice.
- If the slices are of equal length, the new slice should return the elements of the first slice first and then the elements of the second slice.

**Expected function:**
```go
func ConcatAlternate(slice1,slice2 []int) []int {

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Println(ConcatAlternate([]int{1, 2, 3}, []int{4, 5, 6}))
	fmt.Println(ConcatAlternate([]int{2, 4, 6, 8, 10}, []int{1, 3, 5, 7, 9, 11}))
	fmt.Println(ConcatAlternate([]int{1, 2, 3}, []int{4, 5, 6, 7, 8, 9}))
	fmt.Println(ConcatAlternate([]int{1, 2, 3}, []int{}))
}
```
**Output:**
```
[1 4 2 5 3 6]
[1 2 3 4 5 6 7 8 9 10 11]
[4 1 5 2 6 3 7 8 9]
[1 2 3]
```

---

### `concatslice`
**Instructions:** Write a function `ConcatSlice()` that takes two slices of integers as arguments and returns the concatenation of the two slices.

**Expected function:**
```go
func ConcatSlice(slice1, slice2 []int) []int {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Println(piscine.ConcatSlice([]int{1, 2, 3}, []int{4, 5, 6}))
	fmt.Println(piscine.ConcatSlice([]int{}, []int{4, 5, 6, 7, 8, 9}))
	fmt.Println(piscine.ConcatSlice([]int{1, 2, 3}, []int{}))
}
```
**Output:**
```
[1 2 3 4 5 6]
[4 5 6 7 8 9]
[1 2 3]
```

---

### `fprime`
**Instructions:** Write a program that takes a positive `int` and displays its prime factors, followed by a newline (`'\n'`).
- Factors must be displayed in ascending order and separated by `*`.
- If the number of arguments is different from 1, if the argument is invalid, or if the integer does not have a prime factor, the program displays nothing.

**Usage:**
```
$ go run . 225225
3*3*5*5*7*11*13
$ go run . 8333325
3*3*5*5*7*11*13*37
$ go run . 9539
9539
$ go run . 804577
804577
$ go run . 42
2*3*7
$ go run . a

$ go run . 0

$ go run . 1

```

---

### `hiddenp`
**Instructions:** Write a program named `hiddenp` that takes two `strings` as arguments. The program should check if the first string `s1` is hidden in the second `s2`. `s1` is considered hidden in `s2` if it is possible to find each character from `s1` in `s2`, in the same order as they appear in `s1`, but not necessarily consecutively.
- If `s1` is hidden in `s2`, the program should display `1` followed by a newline.
- If `s1` is not hidden in `s2`, the program should display `0` followed by a newline.
- If `s1` is an empty string, it is considered hidden in any string.
- If the number of arguments is different from 2, the program should display nothing.

**Usage:**
```
$ go run . "fgex.;" "tyf34gdgf;'ektufjhgdgex.;.;rtjynur6" | cat -e
1$
$ go run . "abc" "2altrb53c.sse" | cat -e
1$
$ go run . "abc" "btarc" | cat -e
0$
$ go run . "DD" "DABC" | cat -e
0$
$ go run .

```

---

### `inter`
**Instructions:** Write a program that takes two `string` and displays, without doubles, the characters that appear in both `string`, in the order they appear in the first one. The display will be followed by a newline (`'\n'`). If the number of arguments is different from 2, the program displays nothing.

**Usage:**
```
$ go run . "padinton" "paqefwtdjetyiytjneytjoeyjnejeyj"
padinto
$ go run . ddf6vewg64f twthgdwthdwfteewhrtag6h4ffdhsd
df6ewg4

```

---

### `reversestrcap`
**Instructions:** Write a program that takes one or more arguments and that, for each argument, puts the last letter of each word in uppercase and the rest in lowercase. It displays the result followed by a newline (`'\n'`). If there are no argument, the program displays nothing.

**Usage:**
```
$ go run . "First SMALL TesT" | cat -e
firsT smalL tesT$
$ go run . "SEconD Test IS a LItTLE EasIEr" "bEwaRe IT'S NoT HARd WhEN " " Go a dernier 0123456789 for the road e" | cat -e
seconD tesT iS A littlE easieR$
bewarE it'S noT harD wheN $
 gO A dernieR 0123456789 foR thE roaD E$
$ go run .

```

---

### `saveandmiss`
**Instructions:** Write a function called `SaveAndMiss()` that takes a `string` and an `int` as an argument. The function should move through the `string` in sets determined by the `int`, saving the first set, omitting the second, saving the third, and so on, in a 'save' and 'miss' fashion until the end of the `string` is reached. Return a `string` containing the saved characters.
- If the `int` is `0` or a negative number return the original `string`.

**Expected function:**
```go
func SaveAndMiss(arg string, num int) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Println(piscine.SaveAndMiss("123456789", 3))
	fmt.Println(piscine.SaveAndMiss("abcdefghijklmnopqrstuvwyz", 3))
	fmt.Println(piscine.SaveAndMiss("", 3))
	fmt.Println(piscine.SaveAndMiss("hello you all ! ", 0))
	fmt.Println(piscine.SaveAndMiss("what is your name?", 0))
	fmt.Println(piscine.SaveAndMiss("go Exercise Save and Miss", -5))
}
```
**Output:**
```
123789
abcghimnostuz

hello you all ! 
what is your name?
go Exercise Save and Miss
```

---

### `union`
**Instructions:** Write a program that takes two `string` and displays, without doubles, the characters that appear in either one of the `string`. The display will be in the same order that the characters appear on the command line and will be followed by a newline (`'\n'`). If the number of arguments is different from 2, then the program displays a newline (`'\n'`).

**Usage:**
```
$ go run . zpadinton paqefwtdjetyiytjneytjoeyjnejeyj | cat -e
zpadintoqefwjy$
$
$ go run . ddf6vewg64f gtwthgdwthdwfteewhrtag6h4ffdhsd | cat -e
df6vewg4thras$
$
$ go run . rien "cette phrase ne cache rien" | cat -e
rienct phas$
$
$ go run . | cat -e
$
$ go run . rien | cat -e
$
```

---

### `wdmatch`
**Instructions:** Write a program that takes two `string` and checks whether it is possible to write the first `string` with characters from the second `string`. This rewrite must respect the order in which these characters appear in the second `string`. If it is possible, the program displays the `string` followed by a newline (`'\n'`), otherwise it simply displays nothing. If the number of arguments is different from 2, the program displays nothing.

**Usage:**
```
$ go run . 123 123
123
$ go run . faya fgvvfdxcacpolhyghbreda
faya
$ go run . faya fgvvfdxcacpolhyghbred

$ go run . error rrerrrfiiljdfxjyuifrrvcoojh

$ go run . "quarante deux" "qfqfsudf arzgsayns tsregfdgs sjytdekuoixq "
quarante deux
$ go run .

```

---

## Level 6

### `fifthandskip`
**Instructions:** Write a function `FifthAndSkip()` that takes a `string` and returns another `string`. The function separates every five characters of the `string` with a space and removes the sixth one.
- If there are spaces in the middle of a word, ignore them and get the first character after the spaces until you reach a length of 5.
- If the `string` is less than 5 characters return `Invalid Input` followed by a newline `\n`.
- If the `string` is empty return a newline `\n`.

**Expected function:**
```go
func FifthAndSkip(str string) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Print(piscine.FifthAndSkip("abcdefghijklmnopqrstuwxyz"))
	fmt.Print(piscine.FifthAndSkip("This is a short sentence"))
	fmt.Print(piscine.FifthAndSkip("1234"))
}
```
**Output:**
```
abcde ghijk mnopq stuwx z
Thisi ashor sente ce
Invalid Input
```

---

### `notdecimal`
**Instructions:** Write a function called `NotDecimal()` that takes as an argument a `string` in form of a float number with the decimal point and returns a string converted to `int` without the decimal point (you will have to multiply it by 10^n to remove the `.`).
- If the number doesn't have a decimal point or there is only a zero after the `.` return the number followed by a newline `\n`.
- If the argument is empty return a newline `\n`.
- If the argument is not a number return it followed by a newline `\n`.

**Expected function:**
```go
func NotDecimal(dec string) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
)

func main() {
	fmt.Print(NotDecimal("0.1"))
	fmt.Print(NotDecimal("174.2"))
	fmt.Print(NotDecimal("0.1255"))
	fmt.Print(NotDecimal("1.20525856"))
	fmt.Print(NotDecimal("-0.0f00d00"))
	fmt.Print(NotDecimal(""))
	fmt.Print(NotDecimal("-19.525856"))
	fmt.Print(NotDecimal("1952"))
}
```
**Output:**
```
1
1742
1255
120525856
-0.0f00d00

-19525856
1952
```

---

### `revconcatalternate`
**Instructions:** Write a function `RevConcatAlternate()` that receives two slices of `int` as arguments and returns a new slice with alternated values of each slice in reverse order.
- The input slices can have different lengths.
- The new slice should start with the elements from the largest slice first and when they became equal size slices, it should add an element of the first given slice.
- If the slices are of equal length, the new slice should start with an element of the first slice.

**Expected function:**
```go
func RevConcatAlternate(slice1,slice2 []int) []int {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Println(piscine.RevConcatAlternate([]int{1, 2, 3}, []int{4, 5, 6}))
	fmt.Println(piscine.RevConcatAlternate([]int{1, 2, 3}, []int{4, 5, 6, 7, 8, 9}))
	fmt.Println(piscine.RevConcatAlternate([]int{1, 2, 3, 9, 8}, []int{4, 5}))
	fmt.Println(piscine.RevConcatAlternate([]int{1, 2, 3}, []int{}))
}
```
**Output:**
```
[3 6 2 5 1 4]
[9 8 7 3 6 2 5 1 4]
[8 9 3 2 5 1 4]
[3 2 1]
```

---

### `slice`
**Instructions:** The function receives a slice of strings and one or more integers, and returns a slice of strings. The returned slice is part of the received one but cut from the position indicated in the first int, until the position indicated by the second int. In case there only exists one int, the resulting slice begins in the position indicated by the int and ends at the end of the received slice. The integers can be negative.

**Expected function:**
```go
func Slice(a []string, nbrs... int) []string{

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main(){
	a := []string{"coding", "algorithm", "ascii", "package", "golang"}
	fmt.Printf("%#v\n", piscine.Slice(a, 1))
	fmt.Printf("%#v\n", piscine.Slice(a, 2, 4))
	fmt.Printf("%#v\n", piscine.Slice(a, -3))
	fmt.Printf("%#v\n", piscine.Slice(a, -2, -1))
	fmt.Printf("%#v\n", piscine.Slice(a, 2, 0))
}
```
**Output:**
```
[]string{"algorithm", "ascii", "package", "golang"}
[]string{"ascii", "package"}
[]string{"ascii", "package", "golang"}
[]string{"package"}
[]string(nil)
```

---

## Level 7

### `findpairs`
**Instructions:** Write a program that finds all pairs of elements in an integer array that sum up to a given target value. The program should output a list of pairs, each representing the indices of the elements that form the pair.
- Ensure it's possible to have positive or negative integers in the array.
- Ensure each element is used only once in a pair, although the element can be repeated in different pairs.
- Allow for multiple pairs to sum up to the target value.
- Return the message **"No pairs found."** when no pair is present.
- Return the message **"Invalid target sum."** if the target is invalid.
- Return the message **"Invalid number: "** if the number in the array is invalid.
- For any input format that deviates from the specified format `"[1, 2, 3, 4, 5]" "6"`, the program will return an "Invalid input." error message.

**Usage:**
```
$ go run . "[1, 2, 3, 4, 5]" "6"
Pairs with sum 6: [[0 4] [1 3]]
$ go run . "[-1, 2, -3, 4, -5]" "1"
Pairs with sum 1: [[0 1] [2 3]]
$ go run . "[1, 2, 3, 4, 5]" "10"
No pairs found.
$ go run . "[-1, -2, -3, -4, -5]" "-5"
Pairs with sum -5: [[0 3] [1 2]]
$ go run . "[1, 2, 3, 4, 20, -4, 5]" "2 5"
Invalid target sum.
$ go run . "[1, 2, 3, 4, 20, p, 5]" "5"
Invalid number: p
$ go run . "[1, 2, 3, 4" "5"
Invalid input.
$ go run . "1, 2, 3, 4" "5"
Invalid input.
```

---

### `revwstr`
**Instructions:** Write a program that takes a `string` as a parameter, and prints its words in reverse, followed by a newline.
- A word is a sequence of **alphanumerical** characters.
- If the number of arguments is different from 1, the program will display nothing.
- In the parameters that are going to be tested, there will not be any extra spaces.

**Usage:**
```
$ go run . "the time of contempt precedes that of indifference"
indifference of that precedes contempt of time the
$ go run . "abcdefghijklm"
abcdefghijklm
$ go run . "he stared at the mountain"
mountain the at stared he
$ go run . "" | cat-e
$
```

---

### `rostring`
**Instructions:** Write a program that takes a `string` and displays this `string` after rotating it one word to the left. Thus, the first word becomes the last, and others stay in the same order. A word is a sequence of **alphanumerical** characters. Words will be separated by only one space in the output. If the number of arguments is different from 1, the program displays a newline.

**Usage:**
```
$ go run . "abc " | cat -e
abc$
$ go run . "Let there be light"
there be light Let
$ go run . " AkjhZ zLKIJz , 23y"
zLKIJz , 23y AkjhZ
$ go run . | cat -e
$
```

---

### `wordflip`
**Instructions:** Write a function `WordFlip()` that takes a `string` as input and returns it in reverse order.
- The output should be followed by a newline `\n`.
- If the string is empty, return `Invalid Output`.
- Ignore multiple spaces between words and trim any leading or trailing spaces in the string.

**Expected function:**
```go
func WordFlip(str string) string {

}
```

**Usage:**
```go
package main

import (
	"fmt"
	"piscine"
)

func main() {
	fmt.Print(piscine.WordFlip("First second last"))
	fmt.Print(piscine.WordFlip(""))
	fmt.Print(piscine.WordFlip(" "))
	fmt.Print(piscine.WordFlip(" hello all of you! "))
}
```
**Output:**
```
last second First
Invalid Output

you! of all hello
```

---

## Level 8

### `itoabase`
**Instructions:** Write a function that converts an `int` value to a `string` using the specified base in the argument and that returns this `string`. The base is expressed as an `int`, from 2 to 16. The characters comprising the base are the digits from 0 to 9, followed by uppercase letters from A to F. If the value is negative, the resulting `string` has to be preceded by a minus sign `-`. Only valid inputs will be tested.

**Expected function:**
```go
func ItoaBase(value, base int) string {

}
```

---

### `options`
**Instructions:** Write a program that takes an undefined number of arguments which could be considered as `options` and writes on the standard output a representation of those `options` as groups of `bytes` followed by a newline (`'\n'`).
- An `option` is an argument that begins with a `-` and that can have multiple characters which could be: `abcdefghijklmnopqrstuvwxyz`
- All `options` are stocked in a single `int` and each `options` represents a bit of that `int`.
- Launching the program without arguments or with the `-h` flag activated must print all the valid `options` on the standard output.
- The `-h` flag has priority over the others flags when it is called first in one of the arguments.
- A wrong `option` must print `Invalid Option` followed by a newline.

**Usage:**
```
$ go run . | cat -e
options: abcdefghijklmnopqrstuvwxyz$
$ go run . -abc -ijk | cat -e
00000000 00000000 00000111 00000111$
$ go run . -z | cat -e
00000010 00000000 00000000 00000000$
$ go run . -abc -hijk | cat -e
options: abcdefghijklmnopqrstuvwxyz$
$ go run . -h | cat -e
options: abcdefghijklmnopqrstuvwxyz$
$ go run . -zh | cat -e
00000010 00000000 00000000 10000000$
$ go run . -z -h | cat -e
options: abcdefghijklmnopqrstuvwxyz$
$ go run . -hhhhhh | cat -e
options: abcdefghijklmnopqrstuvwxyz$
$ go run . -eeeeee | cat -e
00000000 00000000 00000000 00010000$
$ go run . -% | cat -e
Invalid Option$
$ go run . - | cat -e
Invalid Option$
```

---

### `piglatin`
**Instructions:** Write a **program** that transforms a string passed as argument in its `Pig Latin` version.
- If a word begins with a vowel, just add "ay" to the end.
- If it begins with a consonant, then we take all consonants before the first vowel and we put them on the end of the word and add "ay" at the end.
- Only the latin vowels will be considered as vowel (`aeiou`).
- If the word has no vowels, the program should print "No vowels".
- If the number of arguments is different from one, the program prints nothing.

**Usage:**
```
$ go run .
$ go run . pig | cat -e
igpay$
$ go run . Is | cat -e
Isay$
$ go run . crunch | cat -e
unchcray$
$ go run . crnch | cat -e
No vowels$
$ go run . something else | cat -e
$
```

---

### `romannumbers`
**Instructions:** Write a program called `rn`. The objective is to convert a number, given as an argument, into a roman number and print it with its roman number calculation. The program should have a limit of `4000`. In case of an invalid number, for example `"hello"` or `0` the program should print `ERROR: cannot convert to roman digit`.

Roman Numerals:
| I | 1 | V | 5 | X | 10 | L | 50 | C | 100 | D | 500 | M | 1000 |

Subtractive notation: 4=IV, 9=IX, 40=XL, etc.

**Usage:**
```
$ go run . hello
ERROR: cannot convert to roman digit
$ go run . 123
C+X+X+I+I+I
CXXIII
$ go run . 999
(M-C)+(C-X)+(X-I)
CMXCIX
$ go run . 3999
M+M+M+(M-C)+(C-X)+(X-I)
MMMCMXCIX
$ go run . 4000
ERROR: cannot convert to roman digit
```

---

## Level 9

### `brackets`
**Instructions:** Write a program that takes an undefined number of `string` in arguments. For each argument, if the expression is correctly bracketed, the program prints `OK` followed by a newline, otherwise it prints `Error` followed by a newline. Symbols considered as brackets are parentheses `(` and `)`, square brackets `[` and `]` and curly braces `{` and `}`. Every other symbols are simply ignored. An opening bracket must always be closed by the good closing bracket in the correct order. A `string` which does not contain any bracket is considered as a correctly bracketed `string`. If there is no argument, the program must print nothing.

**Usage:**
```
$ go run . '(johndoe)' | cat -e
OK$
$ go run . '([)]' | cat -e
Error$
$ go run . '' '{[(0 + 0)(1 + 1)](3*(-1)){()}}' | cat -e
OK$
OK$
$ go run .

```

---

### `rpncalc`
**Instructions:** Write a program that takes a `string` which contains an equation written in `Reverse Polish Notation` (RPN) as its first argument, that evaluates the equation, and that prints the result on the standard output followed by a newline. In RPN, every operator encountered evaluates the previous 2 operands. Operands and operators must be spaced by at least one space. Operators: `+`, `-`, `*`, `/`, `%`. If the `string` is not valid or if there is not exactly one argument, `Error` must be printed. If the `string` has extra spaces it is still considered valid. All the given operands must fit in a `int`.

**Usage:**
```
$ go run . "1 2 * 3 * 4 +" | cat -e
10$
$ go run . "1 2 3 4 +" | cat -e
Error$
$ go run . | cat -e
Error$
$ go run . " 1 3 * 2 -" | cat -e
1$
$ go run . " 1 3 * ksd 2 -" | cat -e
Error$
```

---

## Level 10

### `brainfuck`
**Instructions:** Write a `Brainfuck` interpreter program. The source code will be given as the first parameter, and will always be valid with fewer than 4096 operations. Your `Brainfuck` interpreter will consist of an array of 2048 bytes, all initialized to 0, with a pointer to the first byte.

Every operator consists of a single character:
- `>`: increment the pointer.
- `<`: decrement the pointer.
- `+`: increment the pointed byte.
- `-`: decrement the pointed byte.
- `.`: print the pointed byte to standard output.
- `[`: If the byte at the current pointer is 0, skip forward to the command after the matching `]`.
- `]`: If the byte at the current pointer is not 0, jump back to the command after the matching `[`.
- Any other character is treated as a comment and ignored.

**Usage:**
```
$ go run . "++++++++++[>+++++++>++++++++++>+++>+<<<<-]>++.>+.+++++++..+++.>++.<<+++++++++++++++.>.+++.------.--------.>+.>." | cat -e
Hello World!$
$ go run . "+++++[>++++[>++++H>+++++i<<-]>>>++\n<<<<-]>>--------.>+++++.>." | cat -e
Hi$
$ go run . "++++++++++[>++++++++++>++++++++++>++++++++++<<<-]>---.>--.>-.>++++++++++." | cat -e
abc$
$ go run .
$
```
