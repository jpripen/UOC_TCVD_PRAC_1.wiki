# **Práctica 1: Web scraping**


## **Descripción**

Esta práctica se ha realizado bajo el contexto de la asignatura Tipología y ciclo de vida de los datos, perteneciente al Máster en Ciencia de Datos de la Universitat Oberta de Catalunya. En ella, se aplican técnicas de web scraping mediante el lenguaje de programación Python para extraer así datos de la web PlaneCrashInfo y generar un dataset.

## **Miembros del equipo**

La actividad ha sido realizada por Juan Prieto Pena y Juan Alonso Franco Blanco.

## **Ficheros del código fuente**

PreciosViviendaPorPais.py.ipynb

## **Código fuente**

Extrae los precios de la vivienda de la página web del preciosmundi.com 

Para ejecutar el script es necesario instalar la siguientes bibliotecas:

from bs4 import BeautifulSoup

import requests

import pandas as pd

import numpy as np

import time

El script se debe ejecutar de la siguiente manera:

python PreciosViviendaPorPais.py.ipynb --startDate 09/10/2020 --endDate 09/11/2020

Donde startDate es la fecha de inicio y endDate es la fecha de fin del intervalo de tiempo que se desea extraer. Los registros se almacenan en un archivo de tipo CSV.

Actualmente solo extrae el precio promedio de las viviendas de todos los países del mundo.


