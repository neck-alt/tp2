# tp2
1) Crea un programa que imprima en pantalla todos los números enteros desde 0 hasta 100
(incluyendo ambos extremos), en orden creciente, mostrando un número por línea.

for c in range(0,101):
    print (c)

2) Desarrolla un programa que solicite al usuario un número entero y determine la cantidad de
dígitos que contiene.

numero=int(input("ingrese un numero: "))

for numero in range(0,numero):
    print(numero, "contiene  1 cifra")

3) Escribe un programa que sume todos los números enteros comprendidos entre dos valores
dados por el usuario, excluyendo esos dos valores.

inicio= int(input("ingrese un numero: "))
fin= int(input("ingrese otro numero: "))
suma=0
for c in range (inicio+1,fin):
    suma=suma+c   
print(suma)

4) Elabora un programa que permita al usuario ingresar números enteros y los sume en
secuencia. El programa debe detenerse y mostrar el total acumulado cuando el usuario ingrese
un 0.

inicio= int(input("ingrese un numero: "))
fin= int(input("ingrese otro numero: "))    
suma=0
for c in range(inicio+1,fin):
    suma=suma+c
    if c == 0:
        break
    print(suma)

5) Crea un juego en el que el usuario deba adivinar un número aleatorio entre 0 y 9. Al final, el
programa debe mostrar cuántos intentos fueron necesarios para acertar el número.

import random

numero = random.randint(0, 9)
intentos = 0
adivinado = False

print("Adivina el número entre 0 y 9")

while not adivinado:
    entrada = input("Tu número: ")
    intentos = intentos + 1

    if int(entrada) == numero:
        adivinado = True
        print("¡Correcto!")
        print("Intentos usados:", intentos)
    else:
        print("No es ese número. Intenta otra vez.")



6) Desarrolla un programa que imprima en pantalla todos los números pares comprendidos
entre 0 y 100, en orden decreciente.

numero = 100

while numero >= 0:
    if numero % 2 == 0:
        print(numero)
    numero = numero - 1



7) Crea un programa que calcule la suma de todos los números comprendidos entre 0 y un
número entero positivo indicado por el usuario.

numero = int(input("Escribe un número entero positivo: "))
suma = 0
contador = 0

while contador <= numero:
    suma = suma + contador
    contador = contador + 1

print("La suma total es:", suma)



8) Escribe un programa que permita al usuario ingresar 100 números enteros. Luego, el
programa debe indicar cuántos de estos números son pares, cuántos son impares, cuántos son
negativos y cuántos son positivos. (Nota: para probar el programa puedes usar una cantidad
menor, pero debe estar preparado para procesar 100 números con un solo cambio).
cantidad = 100

pares = 0
impares = 0
positivos = 0
negativos = 0

print("Ingresá", cantidad, "números enteros:")


9) Elabora un programa que permita al usuario ingresar 100 números enteros y luego calcule la
media de esos valores. (Nota: puedes probar el programa con una cantidad menor, pero debe
poder procesar 100 números cambiando solo un valor).
contador = 0
while contador < cantidad:
    numero = int(input("Número " + str(contador + 1) + ": "))

    if numero % 2 == 0:
        pares = pares + 1
    else:
        impares = impares + 1

    if numero > 0:
        positivos = positivos + 1
    elif numero < 0:
        negativos = negativos + 1

    contador = contador + 1

print("Cantidad de pares:", pares)
print("Cantidad de impares:", impares)
print("Cantidad de positivos:", positivos)
print("Cantidad de negativos:", negativos)


10) Escribe un programa que invierta el orden de los dígitos de un número ingresado por el
usuario. Ejemplo: si el usuario ingresa 547, el programa debe mostrar 745.

numero = input("Escribí un número: ")
invertido = numero[::-1]
print("Número invertido:", invertido)
