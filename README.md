# Kotlin-AT-2
# Resposta 🎯 1

```kotlin
fun main() {
    val a = readLine()!!.toDouble()
    val b = readLine()!!.toDouble()
    println(a - b)
}
```

# Resposta 🎯 2

```kotlin
fun main() {
    val nome = readLine()!!
    val sobrenome = readLine()!!
    println(nome + " " + sobrenome)
}
```

# Resposta 🎯 3

```kotlin
fun main() {
    val a = readLine()!!.toDouble()
    val b = readLine()!!.toDouble()
    println(a + b)
    println(a - b)
    println(a * b)
    println(a / b)
}
```

# Resposta 🎯 4

```kotlin
fun main() {
    val lado = readLine()!!.toDouble()
    println(lado * lado)
}
```

# Resposta 🎯 5

```kotlin
fun main() {
    val base = readLine()!!.toDouble()
    val altura = readLine()!!.toDouble()
    println((base * altura) / 2)
}
```

# Resposta 🎯 6

```kotlin
fun main() {
    val peso = readLine()!!.toDouble()
    val altura = readLine()!!.toDouble()
    println(peso / (altura * altura))
}
```

# Resposta 🎯 7

```kotlin
fun main() {
    val dias = readLine()!!.toInt()
    val anos = dias / 365
    val meses = (dias % 365) / 30
    val resto = (dias % 365) % 30
    println("$anos anos, $meses meses, $resto dias")
}
```

# Resposta 🎯 8

```kotlin
fun main() {
    val n1 = readLine()!!.toDouble()
    val n2 = readLine()!!.toDouble()
    val n3 = readLine()!!.toDouble()
    println((n1 + n2 + n3) / 3)
}
```

# Resposta 🎯 9

```kotlin
fun main() {
    val seg = readLine()!!.toInt()
    val h = seg / 3600
    val m = (seg % 3600) / 60
    val s = (seg % 3600) % 60
    println("$h:$m:$s")
}
```

# Resposta 🎯 10

```kotlin
import kotlin.math.sqrt
fun main() {
    val x1 = readLine()!!.toDouble()
    val y1 = readLine()!!.toDouble()
    val x2 = readLine()!!.toDouble()
    val y2 = readLine()!!.toDouble()
    val d = sqrt((x2-x1)*(x2-x1)+(y2-y1)*(y2-y1))
    println(d)
}
```

# Resposta 🎯 11

```kotlin
fun main() {
    val a = readLine()!!.toDouble()
    val b = readLine()!!.toDouble()
    val c = readLine()!!.toDouble()
    val r = (a + b)*(a + b)
    val s = (b + c)*(b + c)
    val d = (r + s) / 2
    println(d)
}
```

# Resposta 🎯 12

```kotlin
fun main() {
    val fabrica = readLine()!!.toDouble()
    val total = fabrica + fabrica*0.28 + fabrica*0.45
    println(total)
}
```

# Resposta 🎯 13

```kotlin
fun main() {
    val a = readLine()!!.toDouble()
    val b = readLine()!!.toDouble()
    val c = readLine()!!.toDouble()
    val d = readLine()!!.toDouble()
    val e = readLine()!!.toDouble()
    val f = readLine()!!.toDouble()
    val x = (c*e - b*f)/(a*e - b*d)
    val y = (a*f - c*d)/(a*e - b*d)
    println(x)
    println(y)
}
```

# Resposta 🎯 14

```kotlin
fun main() {
    val salario = readLine()!!.toDouble()
    println(salario * 1.25)
}
```

# Resposta 🎯 15

```kotlin
fun main() {
    val salario = readLine()!!.toDouble()
    val porcento = readLine()!!.toDouble()
    println(salario + salario*porcento/100)
}
```

# Resposta 🎯 16

```kotlin
fun main() {
    val nasc = readLine()!!.toInt()
    val atual = readLine()!!.toInt()
    val anos = atual - nasc
    println(anos)
    println(anos*12)
    println(anos*365)
    println(anos*52)
}
```

# Resposta 🎯 17

```kotlin
fun main() {
    val pesoKg = readLine()!!.toDouble()
    val racaoG = readLine()!!.toDouble()
    val resto = pesoKg*1000 - racaoG*2*5
    println(resto)
}
```

# Resposta 🎯 18

```kotlin
fun main() {
    var a = readLine()!!.toInt()
    var b = readLine()!!.toInt()
    val temp = a
    a = b
    b = temp
    println(a)
    println(b)
}
```

# Resposta 🎯 19

```kotlin
fun main() {
    val c = readLine()!!.toDouble()
    val l = readLine()!!.toDouble()
    val a = readLine()!!.toDouble()
    println(c*l*a)
}
```

# Resposta 🎯 20

```kotlin
fun main() {
    val a = readLine()!!.toInt()
    val b = readLine()!!.toInt()
    val d = a - b
    println(d*d)
}
```

# Resposta 🎯 21

```kotlin
fun main() {
    val dolar = readLine()!!.toDouble()
    val cotacao = readLine()!!.toDouble()
    println(dolar * cotacao)
}
```

# Resposta 🎯 22

```kotlin
fun main() {
    val a = readLine()!!.toInt()
    val b = readLine()!!.toInt()
    val c = readLine()!!.toInt()
    val soma = a+b+c
    println(soma*soma)
}
```

# Resposta 🎯 23

```kotlin
fun main() {
    val a = readLine()!!.toDouble()
    val b = readLine()!!.toDouble()
    println(a+b)
    println(a-b)
    println(a*b)
    println(a/b)
}
```

# Resposta 🎯 24

```kotlin
fun main() {
    val raio = readLine()!!.toDouble()
    val volume = (4.0/3.0) * 3.14159 * (raio*raio*raio)
    println(volume)
}
```

# Resposta 🎯 25

```kotlin
fun main() {
    val n = readLine()!!.toInt()
    println(n-1)
    println(n+1)
}
```
