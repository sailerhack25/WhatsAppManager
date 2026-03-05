# 💬 WhatsApp Manager

Aplicación de escritorio Windows para gestionar **múltiples cuentas de WhatsApp Web** simultáneamente, con sesiones completamente aisladas.

---

## 🚀 Requisitos

| Requisito | Versión |
|-----------|---------|
| Windows | 10/11 |
| .NET SDK | 8.0+ |
| Visual Studio | 2022+ (o VS Code con C# ext.) |
| WebView2 Runtime | Incluido en Windows 11 / descargable |

---

## 📦 Instalación

```bash
# 1. Clonar o descomprimir el proyecto
cd WhatsAppManager

# 2. Restaurar paquetes NuGet
dotnet restore

# 3. Compilar
dotnet build

# 4. Ejecutar
dotnet run
```

> **WebView2 Runtime**: Si el sistema no lo tiene, descárgalo en:  
> https://developer.microsoft.com/microsoft-edge/webview2/

---

## 🏗️ Arquitectura

```
WhatsAppManager/
├── Models/
│   └── WhatsAppAccount.cs       # Modelo de cuenta (Id, Name, Color, Emoji, DataFolder)
│
├── Services/
│   └── AccountManager.cs        # CRUD de cuentas + persistencia JSON
│
├── Controls/
│   ├── AccountSidebarButton     # Botón de cuenta en la barra lateral (con badge)
│   └── WhatsAppTab              # WebView2 encapsulado con sesión aislada
│
├── Views/
│   ├── MainWindow               # Ventana principal (sidebar + área de contenido)
│   └── AddAccountDialog         # Diálogo para agregar cuentas
│
├── Styles/
│   ├── Colors.xaml              # Paleta de colores
│   └── Styles.xaml              # Estilos reutilizables
│
└── App.xaml                     # Punto de entrada WPF
```

---

## 🔑 Concepto clave: Sesiones aisladas

Cada cuenta usa su propio `CoreWebView2Environment` con un `UserDataFolder` único:

```csharp
var env = await CoreWebView2Environment.CreateAsync(
    browserExecutableFolder: null,
    userDataFolder: @"%AppData%\WhatsAppManager\Profiles\Profile_abc123"
);
await WebView.EnsureCoreWebView2Async(env);
```

Los datos se guardan en:
```
C:\Users\{Usuario}\AppData\Roaming\WhatsAppManager\
├── accounts.json          ← lista de cuentas
└── Profiles\
    ├── Profile_abc123\    ← sesión WhatsApp cuenta 1
    ├── Profile_def456\    ← sesión WhatsApp cuenta 2
    └── ...
```

---

## ✨ Funcionalidades

- ✅ Múltiples cuentas de WhatsApp simultáneas
- ✅ Sesiones aisladas (cookies y localStorage independientes)
- ✅ Sesión persistente (no hay que escanear QR cada vez)
- ✅ Badge con contador de mensajes no leídos
- ✅ Indicador visual de cuenta activa
- ✅ Lazy loading (WebView2 se inicia solo al seleccionar la cuenta)
- ✅ Agregar/eliminar/renombrar cuentas
- ✅ Selector de color e ícono por cuenta
- ✅ Datos persistidos en JSON local

---

## 🛠️ Personalización y mejoras sugeridas

### Notificaciones del sistema
```csharp
// En WhatsAppTab.cs, cuando UnreadCount cambie:
new ToastNotificationManager().CreateToastNotifier("WhatsAppManager")
    .Show(new ToastNotification(...));
```

### Minimizar a bandeja del sistema
```csharp
// En MainWindow.xaml.cs:
private NotifyIcon _trayIcon;
// Usar System.Windows.Forms.NotifyIcon o hardcofolio.NotifyIcon.WPF
```

### Auto-inicio con Windows
```csharp
Registry.CurrentUser
    .OpenSubKey(@"SOFTWARE\Microsoft\Windows\CurrentVersion\Run", true)
    .SetValue("WhatsAppManager", Assembly.GetExecutingAssembly().Location);
```

### Empaquetado MSIX
```xml
<!-- En .csproj -->
<PublishSingleFile>true</PublishSingleFile>
<SelfContained>true</SelfContained>
<RuntimeIdentifier>win-x64</RuntimeIdentifier>
```

---

## 📝 Notas de memoria

| Cuentas activas | RAM aproximada |
|-----------------|----------------|
| 1 | ~300 MB |
| 2 | ~500 MB |
| 3 | ~700 MB |
| 4+ | ~900 MB+ |

El **lazy loading** implementado asegura que las cuentas no inicializadas no consumen memoria.

---

## 📄 Licencia

MIT — Libre para uso personal y comercial.
# WhatsAppManager
