¡Hola! Como desarrollador de software, me encanta este desafío. Vamos a estructurar el proyecto **bdcrudVentaTelefonos0619** utilizando una metodología de desarrollo modular. 

Sin embargo, debo hacer una pequeña aclaración técnica antes de empezar: en el ecosistema de Flutter/Dart, **"Antigravity"** no es un framework estándar de agentes; es probable que te refieras a un patrón de arquitectura o a un sistema de orquestación de tareas. Para cumplir con tu solicitud de **agentes, roles y skills**, aplicaremos un enfoque de **Arquitectura Orientada a Servicios (SOA)** adaptada a Flutter, donde cada "agente" es una capa lógica con responsabilidades únicas.

---

## 📅 Plan de Trabajo y Metodología

### Fase 1: Entorno y Firebase
1.  **Creación de Carpeta:** Crear el directorio raíz `crudventas`.
2.  **Consola Firebase:**
    * Crear proyecto en [Firebase Console](https://console.firebase.google.com/).
    * Habilitar **Cloud Firestore** en modo de prueba.
    * Registrar la app (Android/iOS) y descargar el archivo `google-services.json`.
3.  **Configuración Flutter:** Vincular el proyecto mediante `flutterfire configure`.

### Fase 2: Definición de Agentes (Lógica del Proyecto)
Para esta práctica guiada, dividiremos el código en "Agentes" lógicos:
* **Agente de Datos (Repository):** Skill: Comunicación directa con Firestore.
* **Agente de Interfaz (UI):** Skill: Renderizado de formularios y listas.
* **Agente de Validación:** Skill: Asegurar que el salario sea numérico y el nombre no esté vacío.

---

## 🛠 Configuración Técnica

### 1. Dependencias (`pubspec.yaml`)
Para que el proyecto funcione, integra estas librerías bajo `dependencies`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.24.2
  cloud_firestore: ^4.14.0
  intl: ^0.19.0 # Para formatear fechas y salarios
```
*Ejecuta `flutter pub get` en la terminal.*

### 2. Estructura de Carpetas (Clean Architecture)
```text
crudventas/
├── lib/
│   ├── agents/          # Lógica de negocio (Roles y Skills)
│   │   ├── employee_agent.dart
│   ├── models/          # Estructura de datos
│   │   ├── employee_model.dart
│   ├── screens/         # Interfaz de Usuario
│   │   ├── home_screen.dart
│   │   ├── employee_form.dart
│   └── main.dart        # Punto de entrada
└── android/app/google-services.json
```

---

## 👨‍💻 Implementación del Código Funcional

### Paso 1: El Modelo de Datos
Definimos qué es un "Empleado".

```dart
// lib/models/employee_model.dart
class Employee {
  String? id;
  String nombre;
  DateTime fechaNacimiento;
  double salario;

  Employee({this.id, required this.nombre, required this.fechaNacimiento, required this.salario});

  // Convertir a Map para Firebase
  Map<String, dynamic> toMap() => {
    "nombre": nombre,
    "fechaNacimiento": fechaNacimiento,
    "salario": salario,
  };

  // Crear desde Firebase
  factory Employee.fromMap(String id, Map<String, dynamic> map) => Employee(
    id: id,
    nombre: map["nombre"],
    fechaNacimiento: (map["fechaNacimiento"] as dynamic).toDate(),
    salario: map["salario"].toDouble(),
  );
}
```

### Paso 2: El Agente de Firestore (CRUD)
Este "agente" tiene el **rol** de gestionar la persistencia y la **skill** de hablar con la base de datos.

```dart
// lib/agents/employee_agent.dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/employee_model.dart';

class EmployeeAgent {
  final CollectionReference _db = FirebaseFirestore.instance.collection('empleados');

  // Skill: Crear
  Future<void> createEmployee(Employee emp) => _db.add(emp.toMap());

  // Skill: Leer (Stream en tiempo real)
  Stream<List<Employee>> getEmployees() {
    return _db.snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => Employee.fromMap(doc.id, doc.data() as Map<String, dynamic>)).toList());
  }

  // Skill: Actualizar
  Future<void> updateEmployee(Employee emp) => _db.doc(emp.id).update(emp.toMap());

  // Skill: Borrar
  Future<void> deleteEmployee(String id) => _db.doc(id).delete();
}
```

### Paso 3: Flujo de Trabajo en la UI (Interfaz)
Crearemos la pantalla principal que consume al agente.

```dart
// lib/screens/home_screen.dart
import 'package:flutter/material.dart';
import '../agents/employee_agent.dart';
import '../models/employee_model.dart';

class HomeScreen extends StatelessWidget {
  final EmployeeAgent _agent = EmployeeAgent();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("CRUD Empleados - Antigravity Concept")),
      body: StreamBuilder<List<Employee>>(
        stream: _agent.getEmployees(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          final employees = snapshot.data!;
          return ListView.builder(
            itemCount: employees.length,
            itemBuilder: (context, index) {
              final emp = employees[index];
              return ListTile(
                title: Text(emp.nombre),
                subtitle: Text("Salario: \$${emp.salario}"),
                trailing: IconButton(
                  icon: Icon(Icons.delete, color: Colors.red),
                  onPressed: () => _agent.deleteEmployee(emp.id!),
                ),
                onTap: () => _showForm(context, emp), // Para actualizar
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: () => _showForm(context, null),
      ),
    );
  }

  void _showForm(BuildContext context, Employee? employee) {
    // Aquí se implementaría un ShowDialog con los controladores de texto
    // para ejecutar _agent.createEmployee o _agent.updateEmployee
  }
}
```

### Paso 4: Inicialización del Proyecto
En tu `main.dart`, asegúrate de inicializar Firebase:

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(MaterialApp(home: HomeScreen()));
}
```

---

## 🧠 Guía para Estudiantes: Metodología de Agentes

Para que tus alumnos entiendan el flujo "Antigravity/Agentes":

1.  **Agente (¿Quién lo hace?):** Es una clase especializada (ej. `EmployeeAgent`). No mezcla diseño con datos.
2.  **Rol (¿Qué es su cargo?):** Su cargo es "Administrador de Datos".
3.  **Skills (¿Qué sabe hacer?):** Sus funciones `create`, `read`, `update`, `delete`.
4.  **Flujo de Trabajo:** * La **UI** detecta un click (Evento).
    * La **UI** le pide al **Agente** que ejecute una **Skill**.
    * El **Agente** viaja a **Firestore**, realiza el cambio y regresa un éxito/error.

¿Te gustaría que desarrolle el código completo del formulario modal para que los estudiantes solo tengan que copiar, pegar y probar?
