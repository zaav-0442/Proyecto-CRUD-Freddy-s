- Gemini AI

¡Hola! Como desarrollador senior, me encanta la iniciativa de integrar **Antigravity** (un framework orientado a agentes) con un stack clásico como **Flutter y Firebase**. Esta combinación no solo automatiza el flujo de trabajo, sino que eleva la arquitectura del software a un nivel de "Agentes Colaboradores".

A continuación, presento el plan maestro y la guía técnica para construir **bd_crudfreddys0442**.

---

## 1. Plan de Trabajo: Metodología con Agentes (Antigravity)

Para que tus estudiantes entiendan cómo los agentes construyen este CRUD, definiremos el ecosistema de IA que orquestará el código.

### Estructura de Agentes y Roles
| Agente | Rol | Skill (Habilidad) |
| :--- | :--- | :--- |
| **Architect-Bot** | Diseñador de Estructura | Crear carpetas y `pubspec.yaml`. |
| **Firebase-Specialist** | Configuración Cloud | Enlazar Firestore y reglas de seguridad. |
| **Flutter-Dev-Agent** | Programador Dart | Escritura de lógica CRUD y UI. |
| **QA-Agent** | Verificador | Pruebas de flujo de datos y validación de tipos. |

### Flujo de Trabajo (Workflow)
1.  **Inicialización:** Architect-Bot genera el scaffold del proyecto.
2.  **Configuración:** Firebase-Specialist inyecta las dependencias y el archivo `google-services.json`.
3.  **Desarrollo:** Flutter-Dev-Agent crea el modelo `Empleado` y los servicios.
4.  **Integración:** QA-Agent revisa que el flujo de datos Firestore -> App sea bidireccional.

---

## 2. Configuración Inicial y Librerías

### Creación del Proyecto
En tu terminal, ejecuta:
```bash
flutter create crud_freddys
cd crud_freddys
```

### Integración de Librerías (pubspec.yaml)
Para agregar `firebase_core`, abre el archivo `pubspec.yaml` y añade bajo `dependencies`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.24.2
  cloud_firestore: ^4.14.0
```
*Nota: Luego ejecuta `flutter pub get` en la terminal.*

---

## 3. Configuración en Consola Firebase (Firestore)
1.  Ve a [Firebase Console](https://console.firebase.google.com/).
2.  Crea un proyecto llamado `bd_crudfreddys0442`.
3.  Registra tu app (Android/iOS) y descarga el archivo de configuración.
4.  **Crear Base de Datos:**
    * Selecciona **Firestore Database**.
    * Crea una colección llamada **empleados**.
    * Configura las reglas en "Modo de prueba" (para desarrollo inicial).

---

## 4. Estructura de Carpetas Sugerida
```text
crud_freddys/
├── lib/
│   ├── models/
│   │   └── empleado_model.dart
│   ├── services/
│   │   └── firebase_service.dart
│   ├── screens/
│   │   ├── home_screen.dart
│   │   └── add_empleado_screen.dart
│   └── main.dart
└── pubspec.yaml
```

---

## 5. Implementación del Código (Dart)

### A. Modelo de Datos (`models/empleado_model.dart`)
```dart
class Empleado {
  String id;
  String nombre;
  int edad;
  double salario;

  Empleado({required this.id, required this.nombre, required this.edad, required this.salario});

  // Convertir de Firestore a Objeto
  factory Empleado.fromMap(Map<String, dynamic> map, String id) {
    return Empleado(
      id: id,
      nombre: map['nombre'] ?? '',
      edad: map['edad'] ?? 0,
      salario: (map['salario'] ?? 0).toDouble(),
    );
  }

  // Convertir de Objeto a Map para Firebase
  Map<String, dynamic> toMap() {
    return {
      'nombre': nombre,
      'edad': edad,
      'salario': salario,
    };
  }
}
```

### B. Servicio CRUD (`services/firebase_service.dart`)
Aquí es donde ocurre la magia del **Create, Read, Update, Delete**.

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/empleado_model.dart';

FirebaseFirestore db = FirebaseFirestore.instance;

// LEER (Read)
Future<List<Empleado>> getEmpleados() async {
  List<Empleado> empleados = [];
  QuerySnapshot querySnapshot = await db.collection('empleados').get();
  for (var doc in querySnapshot.docs) {
    empleados.add(Empleado.fromMap(doc.data() as Map<String, dynamic>, doc.id));
  }
  return empleados;
}

// CREAR (Create)
Future<void> addEmpleado(String nombre, int edad, double salario) async {
  await db.collection('empleados').add({
    'nombre': nombre,
    'edad': edad,
    'salario': salario,
  });
}

// ACTUALIZAR (Update)
Future<void> updateEmpleado(String id, String newNombre, int newEdad, double newSalario) async {
  await db.collection('empleados').doc(id).update({
    'nombre': newNombre,
    'edad': newEdad,
    'salario': newSalario,
  });
}

// BORRAR (Delete)
Future<void> deleteEmpleado(String id) async {
  await db.collection('empleados').doc(id).delete();
}
```

### C. Punto de Entrada (`main.dart`)
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // Inicialización vital
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'CRUD Freddys',
      theme: ThemeData(primarySwatch: Colors.deepPurple),
      home: const HomeScreen(),
    );
  }
}
```

---

## 6. Práctica Guiada para Estudiantes (Antigravity Workflow)

Para implementar esto usando la metodología de agentes en clase:

1.  **Definición de Skill:** El estudiante debe programar el agente para que valide que el campo "edad" sea siempre un entero positivo.
2.  **Interacción de Agentes:**
    * **Agente A (UI):** Envía un mensaje "Solicito guardar empleado Freddy, 25 años, 1500 USD".
    * **Agente B (Firebase):** Recibe el mensaje, valida con su "Skill de Datos" y ejecuta la función `addEmpleado`.
3.  **Práctica:** Pide a los alumnos que creen un **"Agente Auditor"** que registre en un log cada vez que un salario mayor a 5000 USD sea ingresado.
