# Analizador de gastos personal

El mismo programa hecho en varias plataformas, para comparar cómo se resuelve lo mismo en cada una. Genera 5.000 transacciones financieras simuladas y las analiza: patrones de gasto por categoría y anomalías, o sea los gastos que se salen de lo normal.

Los datos son inventados en cada corrida. No lee tu banco ni tus gastos reales; la gracia era el análisis, no la contabilidad.

## Versiones

### Web — HTML, CSS y JavaScript

La primera que hice. Abrí `index.html` en el navegador y tocá "Analizar Datos". La lógica está en `script.js` y el estilo en `style.css`. Sin servidor.

### Escritorio — Python con PySimpleGUI

Todo en `analizador_app.py`, con pandas para el análisis.

```bash
pip install pandas PySimpleGUI
python analizador_app.py
```

### Escritorio — C# con WPF

`MainWindow.xaml` define la ventana y `MainWindow.xaml.cs` la lógica. Creá un proyecto "WPF Application" en Visual Studio, copiá los dos archivos y ejecutalo con F5.

### Android — Kotlin

En `app/src/main/java/com.tudominio.analizadorandroid/MainActivity.kt`, con su layout en `app/src/main/res/layout/activity_main.xml`. Creá un proyecto "Empty Views Activity" en Android Studio, copiá los archivos y ejecutalo en un emulador o teléfono.

### iOS — Swift con SwiftUI

Todo en `ContentView.swift`. Creá un proyecto "App" con SwiftUI en Xcode, pegá el código y ejecutalo en el simulador.

### Flutter — Dart

`main.dart`, con la interfaz y el análisis en un solo archivo. Pegalo en el `main.dart` de un proyecto Flutter y corré la app.

## Estado

Proyecto de comparación entre plataformas, terminado como ejercicio. Cada versión genera y analiza sus propios datos simulados; ninguna guarda nada entre corridas.
