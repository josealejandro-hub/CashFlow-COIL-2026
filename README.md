# CashFlow - COIL 2026

Sistema básico de gestión de ventas para pequeños negocios, desarrollado en Python con programación orientada a objetos.

**Equipo:** EsmeTech | Ecuador | Modalidad individual

## Descripción

El registro manual de ventas puede generar errores en los cálculos y dificultar el control de los ingresos. CashFlow permite organizar los productos de una venta, calcular subtotales y obtener un comprobante sencillo.

Esta versión corresponde al prototipo de la sesión 2 del COIL.

## Tecnologías utilizadas

- Python 3.9 o superior
- Decimal (biblioteca estándar de Python)
- Git y GitHub

## Clases del sistema

| Clase | Función |
| --- | --- |
| Producto | Guarda el nombre, identificador y precio del producto. |
| DetalleVenta | Registra la cantidad y el precio de la venta y calcula el subtotal. |
| Venta | Agrupa los detalles, calcula el total y genera el comprobante. |

## Diagrama de clases

![Diagrama UML del prototipo](assets/diagrama_uml.png)

## Estructura del proyecto

```text
CashFlow-COIL-2026/
├── assets/
│   └── diagrama_uml.png
├── cashflow.py
├── .gitignore
└── README.md
```

## Instrucciones de ejecución

Abrir la carpeta del proyecto en Visual Studio Code y ejecutar en la terminal:

```bash
py cashflow.py
```

Si se usa Linux o macOS, se puede ejecutar `python3 cashflow.py`.

## Pruebas del prototipo

El archivo crea dos ventas de ejemplo y comprueba que sus totales sean $6.75 y $1.75. También verifica que modificar el precio de un producto no cambie el total de la venta anterior.

## Alcance

Prototipo en consola. Los datos son de prueba y se mantienen en memoria. No utiliza base de datos ni genera facturas fiscales.

Proyecto COIL: PUCE Esmeraldas y UFPS Ocaña.
