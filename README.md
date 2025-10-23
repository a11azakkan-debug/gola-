def factorial(n):
    """
    Calcula el factorial de un número n.
    
    Parámetros:
    n (int): El número del cual se desea calcular el factorial.
    
    Retorna:
    int: El factorial del número n.
    """
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)

# Ejemplo de uso
if __name__ == "__main__":
    numero = int(input("Introduce un número para calcular su factorial: "))
    resultado = factorial(numero)
    print(f"El factorial de {numero} es {resultado}.")
