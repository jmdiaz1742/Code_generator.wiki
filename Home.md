# Embedded code generator

## What is this?

A java-based application to configure different peripherals in a microcontroller through a UI, and generate source code configuration files to be used with a C based framework (Link to come). This can greatly speed up development of a project, and reduce development errors in lower layers.

## Why another peripheral configurator?

You might already be familiar with other peripheral configurators (Atmel start, Cube MX, etc.). And while a lot of them are great, they are made by manufacturers only for their products.
The purpose of this project is to provide a peripheral configurator that is as universal as possible, so you have only one learning curve, and can even reuse code across different hardware.

## What is supported?

Unfortunately right now only a limited number of peripherals are supported, but this list is expanding
* GPIO
* ADC
* UART
