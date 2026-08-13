// =========================================================================
// SISTEMA DE CALIBRACIÓN METROLÓGICO AUTOMÁTICO - WEB SERVER WI-FI (ASÍNCRONO)
// 12 PUNTOS | RELOJ FLUIDO JS | CAPTURA FOTO AUTOMÁTICA | CONTROL IP MAESTRO
// =========================================================================
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// ⚠️ REEMPLAZA AQUÍ CON EL NOMBRE Y CONTRASEÑA DE TU RED WI-FI DE CASA (2.4 GHz)
const char* ssid = "EX SCIENTIA VERITAS-2.4G";
const char* password = "bMYsHvN4";

AsyncWebServer server(80);

// Dirección I2C estándar 0x27 para la pantalla 16x2
LiquidCrystal_I2C lcd(0x27, 20, 2);

const int pinesCronometros[] = {2, 4, 5, 12, 13, 14, 15, 18, 19, 23};
const int numCronometros = 10;

// Máscara de bits para escritura simultánea en registros GPIO (pines 0 a 31)
const uint32_t MASCARA_PINES = (1UL << 2)  | (1UL << 4)  | (1UL << 5)  | 
                               (1UL << 12) | (1UL << 13) | (1UL << 14) | 
                               (1UL << 15) | (1UL << 18) | (1UL << 19) | 
                               (1UL << 23);

// -------------------------------------------------------------------------
// ESTRUCTURA DINÁMICA DE PUNTOS (AMPLIADO A 12 PUNTOS MÁXIMO)
// -------------------------------------------------------------------------
struct PuntoMetrologico {
  long horas;
  long minutos;
  long segundos;
};

const int MAX_PUNTOS = 12;
PuntoMetrologico secuenciaPuntos[MAX_PUNTOS];
int numPuntosActivos = 0; 
int puntoActual = 0; 

unsigned long tiempoPausaMsConfigurado = 15000; // Por defecto 15s
unsigned long inicioPausaMs = 0;

// Variables de Control de Tiempo
unsigned long tiempoBaseMiliseis = 0;
unsigned long tiempoPausadoAcumulado = 0;
unsigned long momentoPausa = 0;

long horaObjetivo = 0, minObjetivo = 0, segObjetivo = 0;
unsigned long totalMilisegundosObjetivo = 0;

bool corriendo = false;
bool disparoProgramado = false;
bool primerArranqueRealizado = false;

bool pulsoActivo = false;
unsigned long inicioPulso = 0;

enum EstadoSistema { ESPERANDO, PROGRAMADO, CORRIENDO, CONGELADO, FINALIZADO };
EstadoSistema estadoActual = ESPERANDO;

unsigned long ultimoRefrescoLCD = 0;

// Control de IP del Operador Maestro
String ipOperadorMaster = "";

// INTERFAZ WEB HTML/CSS/JS (12 PUNTOS + RELOJ FLUIDO + CÁMARA + BLOQUEO MAESTRO)
// =========================================================================
const char HTML_PANEL[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Laboratorio de Metrología - EXV</title>
    <style>
        * { box-sizing: border-box; }
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            background: #ffffff; 
            color: #ffffff; 
            text-align: center; 
            margin: 0; 
            padding: 20px; 
        }
        .card { 
            background: #d90429; 
            max-width: 520px; 
            margin: 0 auto; 
            padding: 25px 20px; 
            border-radius: 18px; 
            box-shadow: 0 10px 25px rgba(0,0,0,0.25); 
            border: 3px solid #b7021a; 
        }
        .header-container { 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            gap: 15px; 
            margin-bottom: 20px; 
        }
        .logo-wrapper {
            background: #ffffff;
            border-radius: 50%;
            padding: 1.5px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 3px 8px rgba(0,0,0,0.3);
            width: 88px;
            height: 88px;
            min-width: 88px;
        }
        .logo-img { width: 100%; height: 100%; display: block; }
        h1 { 
            color: #ffffff; font-size: 20px; margin: 0; 
            text-transform: uppercase; letter-spacing: 0.5px; 
            text-align: left; line-height: 1.2; font-weight: 800; 
        }
        .subtitle { 
            color: #f8fafc; font-size: 13px; margin-top: 4px; 
            font-weight: 500; opacity: 0.95; text-align: left; 
        }
        .status-box { 
            background: #1e1e1e; padding: 15px; border-radius: 10px; 
            border: 2px solid #000000; margin: 0 auto 20px auto; 
            box-shadow: inset 0 2px 5px rgba(0,0,0,0.5); max-width: 460px;
        }
        .time-display { 
            font-size: 34px; font-weight: bold; color: #4ade80; 
            font-family: 'Courier New', Courier, monospace; letter-spacing: 2px; 
        }
        .state-display { font-size: 14px; color: #fbbf24; margin-top: 5px; font-weight: bold; }
        .config-box { 
            text-align: left; background: #ffffff; color: #1e293b; 
            padding: 18px 20px; border-radius: 12px; margin: 0 auto 20px auto; 
            max-width: 460px; box-shadow: 0 4px 8px rgba(0,0,0,0.15); 
        }
        .pausa-selector {
            display: flex; align-items: center; justify-content: space-between;
            font-weight: bold; color: #0f172a; font-size: 15px;
        }
        .punto-row { 
            display: flex; align-items: center; justify-content: space-between; 
            margin-bottom: 8px; font-size: 15px; font-weight: 600; 
        }
        .punto-row input[type="text"] { 
            width: 110px; text-align: center; background: #f1f5f9; 
            border: 2px solid #cbd5e1; color: #0f172a; padding: 6px; 
            border-radius: 6px; font-weight: bold; font-size: 14px; 
        }
        .btn-container { max-width: 460px; margin: 0 auto; }
        .btn { 
            border: none; padding: 12px; font-size: 15px; font-weight: bold; 
            border-radius: 8px; cursor: pointer; margin: 4px; width: 47%; 
            transition: 0.2s; box-shadow: 0 4px 6px rgba(0,0,0,0.2); 
        }
        .btn-save { background: #0284c7; color: white; width: 96%; margin-bottom: 8px; font-size: 16px; }
        .btn-start { background: #16a34a; color: white; }
        .btn-reset { background: #1e293b; color: white; }
        .btn:hover:not(:disabled) { opacity: 0.9; transform: translateY(-1px); }
        .btn:disabled { background: #94a3b8; cursor: not-allowed; opacity: 0.6; }
        hr { border: 0; border-top: 2px solid #e2e8f0; margin: 12px 0; }
        
        /* Video oculto para captura automatizada */
        #webcam-video { display: none; }
        .cam-status { font-size: 12px; color: #94a3b8; margin-top: 10px; }
    </style>
</head>
<body>
<div class="card">
    <div class="header-container">
        <div class="logo-wrapper">
            <svg class="logo-img" viewBox="0 0 300 300">
                <circle cx="150" cy="150" r="146" fill="none" stroke="#d90429" stroke-width="5"/>
                <circle cx="150" cy="150" r="143" fill="#ffffff"/>
                <circle cx="150" cy="150" r="110" fill="#d90429"/>
                <circle cx="150" cy="150" r="66" fill="#ffffff"/>
                <circle cx="150" cy="150" r="60" fill="#d90429"/>
                <text x="150" y="166" font-family="sans-serif" font-size="52" font-weight="900" fill="#ffffff" text-anchor="middle" font-style="italic">EXV</text>
            </svg>
        </div>
        <div>
            <h1>Laboratorio de Metrología</h1>
            <div class="subtitle">Control Web - Patrón de Tiempo ESP32</div>
        </div>
    </div>
    
    <div class="status-box">
        <div class="time-display" id="reloj">00:00:00.000</div>
        <div class="state-display" id="estadoTXT">ESTADO: ESPERANDO...</div>
        <div class="cam-status" id="camStatus">📷 Cámara: Inicializando...</div>
    </div>
    
    <div class="config-box" id="configBox">
        <div class="pausa-selector">
            <span>Tiempo de Pausa:</span>
            <div>
                <label style="cursor:pointer; margin-right:8px;"><input type="radio" name="pausa" id="p15" value="15" checked> 15s</label>
                <label style="cursor:pointer;"><input type="radio" name="pausa" id="p30" value="30"> 30s</label>
            </div>
        </div>
        <hr>
        <div class="punto-row"><label><input type="checkbox" id="c1" checked> Punto 1:</label><input type="text" id="t1" value="00:00:30"></div>
        <div class="punto-row"><label><input type="checkbox" id="c2" checked> Punto 2:</label><input type="text" id="t2" value="00:01:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c3" checked> Punto 3:</label><input type="text" id="t3" value="00:05:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c4" checked> Punto 4:</label><input type="text" id="t4" value="00:10:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c5" checked> Punto 5:</label><input type="text" id="t5" value="00:30:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c6" checked> Punto 6:</label><input type="text" id="t6" value="01:00:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c7" checked> Punto 7:</label><input type="text" id="t7" value="02:00:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c8" checked> Punto 8:</label><input type="text" id="t8" value="03:00:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c9" checked> Punto 9:</label><input type="text" id="t9" value="04:00:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c10" checked> Punto 10:</label><input type="text" id="t10" value="05:00:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c11" checked> Punto 11:</label><input type="text" id="t11" value="07:00:00"></div>
        <div class="punto-row"><label><input type="checkbox" id="c12" checked> Punto 12:</label><input type="text" id="t12" value="08:00:00"></div>
    </div>
    
    <div class="btn-container">
        <button class="btn btn-save" id="btnSave" onclick="guardarSecuencia()">1. GUARDAR SECUENCIA</button><br>
        <button class="btn btn-start" id="btnStart" onclick="iniciarConteo()">2. START</button>
        <button class="btn btn-reset" id="btnReset" onclick="resetConteo()">RESET / ABORTAR</button>
    </div>
</div>

<video id="webcam-video" autoplay playsinline></video>
<canvas id="webcam-canvas" style="display:none;"></canvas>

<script>
    let localMs = 0;
    let isRunning = false;
    let lastEstadoServer = "";
    let fotoTomadaEnPausa = false;

    // Inicializar Cámara Web del Navegador (Permanente tras el 1er permiso)
    async function initCamera() {
        try {
            const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" }, audio: false });
            const video = document.getElementById('webcam-video');
            video.srcObject = stream;
            await video.play();
            document.getElementById('camStatus').innerText = "📷 Cámara Activa y Lista";
        } catch (err) {
            document.getElementById('camStatus').innerText = "⚠️ Error de Cámara: Permiso denegado";
        }
    }
    initCamera();

    function tomarFotoAutomatica(puntoNum) {
        const video = document.getElementById('webcam-video');
        const canvas = document.getElementById('webcam-canvas');
        if (!video.srcObject) return;
        
        canvas.width = video.videoWidth || 1280;
        canvas.height = video.videoHeight || 720;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
        
        const fechaStr = new Date().toISOString().replace(/[:.]/g, '-');
        const link = document.createElement('a');
        link.download = `Calibracion_Punto_${puntoNum}_${fechaStr}.jpg`;
        link.href = canvas.toDataURL('image/jpeg', 0.9);
        link.click();
    }

    function guardarSecuencia() {
        let p = new URLSearchParams();
        p.append('pausa', document.getElementById('p15').checked ? '15' : '30');
        for(let i = 1; i <= 12; i++){
            p.append('c' + i, document.getElementById('c' + i).checked ? '1' : '0');
            p.append('t' + i, document.getElementById('t' + i).value);
        }
        fetch('/save?' + p.toString())
            .then(r => r.text())
            .then(txt => alert(txt))
            .catch(e => alert('Error al guardar'));
    }

    function iniciarConteo() {
        fetch('/cmd?action=START')
            .then(r => r.text())
            .then(txt => {
                if(txt.includes("DENEGADO")) alert(txt);
            }).catch(e => {});
    }

    function resetConteo() {
        if(confirm("¿Estás seguro de abortar o reiniciar el ensayo en curso?")) {
            fetch('/cmd?action=RESET')
                .then(r => r.text())
                .then(txt => {
                    if(txt.includes("DENEGADO")) alert(txt);
                    else location.reload();
                }).catch(e => {});
        }
    }

    // Bucle del Reloj Fluido local (60 fps)
    setInterval(() => {
        if (isRunning) {
            localMs += 100; // Avanza fluido
            actualizarRelojVisual(localMs);
        }
    }, 100);

    function actualizarRelojVisual(ms) {
        let totalSeg = Math.floor(ms / 1000);
        let h = Math.floor(totalSeg / 3600);
        let m = Math.floor((totalSeg / 60) % 60);
        let s = totalSeg % 60;
        let milis = ms % 1000;
        
        let bufT = (h < 10 ? "0" + h : h) + ":" + 
                   (m < 10 ? "0" + m : m) + ":" + 
                   (s < 10 ? "0" + s : s) + "." + 
                   String(milis).padStart(3, '0');
        document.getElementById('reloj').innerText = bufT;
    }

    // Consulta de sincronización al ESP32 (cada 1000ms)
    setInterval(() => {
        fetch('/status')
            .then(r => r.json())
            .then(d => {
                if(d.ms !== undefined) {
                    // Sincronización silenciosa para evitar desfase
                    if (Math.abs(localMs - d.ms) > 300) {
                        localMs = d.ms;
                    }
                }
                if(d.tiempo) {
                    document.getElementById('reloj').innerText = d.tiempo;
                }
                if(d.estado) {
                    document.getElementById('estadoTXT').innerText = d.estado;
                }
                
                isRunning = d.running;
                
                // Detectar entrada en pausa CONGELADO para disparar foto automática única vez
                if (d.estado && d.estado.includes("CONGELADO")) {
                    if (!fotoTomadaEnPausa) {
                        let match = d.estado.match(/P(\d+)/);
                        let pNum = match ? match[1] : "X";
                        tomarFotoAutomatica(pNum);
                        fotoTomadaEnPausa = true;
                    }
                } else {
                    fotoTomadaEnPausa = false;
                }

                // Bloqueo visual si el ensayo ya inició o si es espectador sin privilegios master
                if (d.running || (d.estado && (d.estado.includes("CONGELADO") || d.estado.includes("CORRIENDO")))) {
                    document.getElementById('configBox').style.opacity = "0.5";
                    document.getElementById('btnSave').disabled = true;
                    document.getElementById('btnStart').disabled = true;
                    
                    if (!d.esMaster) {
                        document.getElementById('btnReset').disabled = true;
                        document.getElementById('btnReset').innerText = "BLOQUEADO (Espectador)";
                    } else {
                        document.getElementById('btnReset').disabled = false;
                        document.getElementById('btnReset').innerText = "RESET / ABORTAR";
                    }
                } else {
                    document.getElementById('configBox').style.opacity = "1";
                    document.getElementById('btnSave').disabled = false;
                    document.getElementById('btnStart').disabled = false;
                    document.getElementById('btnReset').disabled = false;
                    document.getElementById('btnReset').innerText = "RESET / ABORTAR";
                }
            })
            .catch(e => {});
    }, 1000);
</script>
</body>
</html>
)rawliteral";

// RUTINAS DE HARDWARE METROLÓGICO
// =========================================================================
inline void activarPinesSimultaneo() {
  REG_WRITE(GPIO_OUT_W1TS_REG, MASCARA_PINES); // 0 µs desfase
}

inline void desactivarPinesSimultaneo() {
  REG_WRITE(GPIO_OUT_W1TC_REG, MASCARA_PINES); 
}

void imprimirTiempoEnLcd(long h, long m, long s);
void cargarPuntoActual();
void cambiarEstado(EstadoSistema nuevoEstado);
void iniciarPulsoSimultaneo();
void actualizarLCDDinamico(long h, long m, long s);

// =========================================================================
// SETUP
// =========================================================================
void setup() {
  Serial.begin(115200); 

  for (int i = 0; i < numCronometros; i++) { pinMode(pinesCronometros[i], OUTPUT); }
  desactivarPinesSimultaneo();

  Wire.begin(21, 22); 
  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0); lcd.print(" LAB. METROLOGIA ");
  lcd.setCursor(0, 1); lcd.print(" CONECTANDO WIFI ");
  
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) { delay(500); Serial.print("."); }

  Serial.println("\n[Wi-Fi CONECTADO]");
  Serial.print("Servidor Web Asíncrono en IP: http://");
  Serial.println(WiFi.localIP());

  lcd.clear();
  lcd.setCursor(0, 0); lcd.print("WEB SERVER IP:");
  lcd.setCursor(0, 1); lcd.print(WiFi.localIP());

  // --- RUTAS DEL SERVIDOR WEB ASÍNCRONO ---
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) { 
    request->send(200, "text/html", HTML_PANEL); 
  });

  server.on("/save", HTTP_GET, [](AsyncWebServerRequest *request) {
    if (estadoActual == CORRIENDO || estadoActual == CONGELADO) {
        request->send(403, "text/plain", "Acceso denegado: Ensayo en curso.");
        return;
    }

    if (request->hasParam("pausa")) {
        tiempoPausaMsConfigurado = request->getParam("pausa")->value().toInt() * 1000UL;
    }
   
    numPuntosActivos = 0;
    for (int i=1; i<=12; i++) {
        if (request->hasParam("c"+String(i)) && request->getParam("c"+String(i))->value() == "1") {
            String t = request->hasParam("t"+String(i)) ? request->getParam("t"+String(i))->value() : "00:00:00";
            int h=0, m=0, s=0;
            sscanf(t.c_str(), "%d:%d:%d", &h, &m, &s);
            secuenciaPuntos[numPuntosActivos].horas = h;
            secuenciaPuntos[numPuntosActivos].minutos = m;
            secuenciaPuntos[numPuntosActivos].segundos = s;
            numPuntosActivos++;
        }
    }
    
    puntoActual = 0;
    if (numPuntosActivos > 0) {
        cargarPuntoActual();
        cambiarEstado(PROGRAMADO);
        request->send(200, "text/plain", "¡Secuencia Guardada! Puntos activos: " + String(numPuntosActivos));
    } else {
        cambiarEstado(ESPERANDO);
        request->send(200, "text/plain", "Atención: No hay puntos activos.");
    }
  });

  server.on("/cmd", HTTP_GET, [](AsyncWebServerRequest *request) {
    String cmd = request->hasParam("action") ? request->getParam("action")->value() : "";
    String clienteIP = request->client()->remoteIP().toString();
    
    if (cmd == "START" && numPuntosActivos > 0) {
        if (estadoActual == FINALIZADO) { 
            request->send(200, "text/plain", "Resetea primero"); 
            return; 
        }
        
        // Registrar IP Operador Maestro si es el arranque inicial
        if (ipOperadorMaster == "") {
            ipOperadorMaster = clienteIP;
        }

        if (!primerArranqueRealizado) { 
            tiempoBaseMiliseis = millis(); 
            primerArranqueRealizado = true; 
        } else if (estadoActual == CONGELADO) { 
            tiempoPausadoAcumulado += (millis() - inicioPausaMs); 
        }
        
        disparoProgramado = true;
        corriendo = true;
        cambiarEstado(CORRIENDO);
        iniciarPulsoSimultaneo();
        request->send(200, "text/plain", "START OK");
    } 
    else if (cmd == "RESET") {
        // Validar que solo el Master IP pueda resetear/abortar si está activo
        if (ipOperadorMaster != "" && clienteIP != ipOperadorMaster && (estadoActual == CORRIENDO || estadoActual == CONGELADO)) {
            request->send(403, "text/plain", "Acceso denegado: Solo el Operador Maestro puede abortar.");
            return;
        }

        if (corriendo) iniciarPulsoSimultaneo(); 
        corriendo = false; 
        disparoProgramado = false; 
        primerArranqueRealizado = false;
        tiempoBaseMiliseis = 0; 
        tiempoPausadoAcumulado = 0; 
        momentoPausa = 0; 
        puntoActual = 0;
        ipOperadorMaster = ""; // Liberar control maestro
        
        if (numPuntosActivos > 0) { 
            cargarPuntoActual(); 
            cambiarEstado(PROGRAMADO); 
        } else { 
            cambiarEstado(ESPERANDO); 
        }
        request->send(200, "text/plain", "RESET OK");
    } else {
        request->send(200, "text/plain", "Comando no reconocido");
    }
  });

  server.on("/status", HTTP_GET, [](AsyncWebServerRequest *request) {
    unsigned long msC = 0;
    if (primerArranqueRealizado) {
        msC = corriendo ? (millis() - tiempoBaseMiliseis - tiempoPausadoAcumulado) : (momentoPausa - tiempoBaseMiliseis - tiempoPausadoAcumulado);
    }
    long totalSeg = msC / 1000;
    char bufT[32];
    snprintf(bufT, sizeof(bufT), "%02ld:%02ld:%02ld.%03ld", totalSeg/3600, (totalSeg/60)%60, totalSeg%60, msC%1000);
    
    String txtEstado = "";
    if(estadoActual == ESPERANDO) txtEstado = "ESPERANDO CONFIGURACIÓN";
    else if(estadoActual == PROGRAMADO) txtEstado = "LISTO (PUNTO 1/" + String(numPuntosActivos) + ")";
    else if(estadoActual == CORRIENDO) txtEstado = "CORRIENDO HACIA PUNTO " + String(puntoActual + 1);
    else if(estadoActual == FINALIZADO) txtEstado = "ENSAYO FINALIZADO";
    else if(estadoActual == CONGELADO) {
        long rest = (tiempoPausaMsConfigurado/1000) - ((millis() - inicioPausaMs) / 1000);
        if(rest < 0) rest = 0;
        txtEstado = "CONGELADO P" + String(puntoActual+1) + " (Quedan: " + String(rest) + "s)";
    }

    String clienteIP = request->client()->remoteIP().toString();
    bool esMaster = (ipOperadorMaster == "" || clienteIP == ipOperadorMaster);

    String json = "{";
    json += "\"tiempo\":\"" + String(bufT) + "\",";
    json += "\"ms\":" + String(msC) + ",";
    json += "\"running\":" + String(corriendo ? "true" : "false") + ",";
    json += "\"esMaster\":" + String(esMaster ? "true" : "false") + ",";
    json += "\"estado\":\"" + txtEstado + "\"";
    json += "}";
    
    request->send(200, "application/json", json);
  });

  server.begin();
  delay(2000);
  cambiarEstado(ESPERANDO);
}

// =========================================================================
// LOOP PRINCIPAL 
// =========================================================================
void loop() {
  unsigned long msActuales = millis();

  if (pulsoActivo && (msActuales - inicioPulso >= 500)) {
    desactivarPinesSimultaneo();
    pulsoActivo = false;
  }

  unsigned long milisegundosCorrientes = 0;
  if (primerArranqueRealizado) {
    milisegundosCorrientes = corriendo ? (msActuales - tiempoBaseMiliseis - tiempoPausadoAcumulado) : (momentoPausa - tiempoBaseMiliseis - tiempoPausadoAcumulado);
  }

  long totalSegundos = milisegundosCorrientes / 1000;
  long horaPatron = (totalSegundos / 3600);
  long minPatron = (totalSegundos / 60) % 60;
  long segPatron = totalSegundos % 60;

  // Control de disparo automático
  if (corriendo && disparoProgramado) {
    if (milisegundosCorrientes >= totalMilisegundosObjetivo) {
        iniciarPulsoSimultaneo();
        momentoPausa = msActuales; 
        corriendo = false;
        disparoProgramado = false;
        inicioPausaMs = msActuales;
        cambiarEstado(CONGELADO);
        Serial.println("\n[CORTE] Punto alcanzado. Registre datos y foto.");
    }
  }

  // Gestor de Pausa
  if (estadoActual == CONGELADO) {
    unsigned long tiempoTranscurridoPausa = msActuales - inicioPausaMs;
    if (tiempoTranscurridoPausa >= tiempoPausaMsConfigurado) {
        tiempoPausadoAcumulado += tiempoTranscurridoPausa;
        puntoActual++;
        if (puntoActual < numPuntosActivos) {
            cargarPuntoActual();
            corriendo = true;
            disparoProgramado = true;
            cambiarEstado(CORRIENDO);
            Serial.println("\n[AUTO-AVANCE] Iniciando hacia el siguiente punto...");
        } else {
            cambiarEstado(FINALIZADO);
            Serial.println("\n[FIN] Ensayo completado.");
        }
    }
  }

  // Refresco LCD (150ms)
  if (msActuales - ultimoRefrescoLCD >= 150) {
    ultimoRefrescoLCD = msActuales;
    actualizarLCDDinamico(horaPatron, minPatron, segPatron);
  }
}

// =========================================================================
// FUNCIONES AUXILIARES
// =========================================================================
void cargarPuntoActual() {
  horaObjetivo = secuenciaPuntos[puntoActual].horas;
  minObjetivo  = secuenciaPuntos[puntoActual].minutos;
  segObjetivo  = secuenciaPuntos[puntoActual].segundos;
  totalMilisegundosObjetivo = ((horaObjetivo *3600) + (minObjetivo * 60) + segObjetivo) * 1000UL;
}

void iniciarPulsoSimultaneo() {
  activarPinesSimultaneo(); 
  inicioPulso = millis();
  pulsoActivo = true;
}

void cambiarEstado(EstadoSistema nuevoEstado) {
  estadoActual = nuevoEstado;
  lcd.clear(); 
  switch(estadoActual) {
    case ESPERANDO: lcd.print("EST: ESPERANDO.."); break;
    case PROGRAMADO: 
        lcd.print("P1/"); lcd.print(numPuntosActivos); lcd.print(" READY"); 
        lcd.setCursor(0, 1); lcd.print("META: "); imprimirTiempoEnLcd(horaObjetivo, minObjetivo, segObjetivo); 
        break;
    case CORRIENDO: lcd.print("P"); lcd.print(puntoActual + 1); lcd.print("/"); lcd.print(numPuntosActivos); lcd.print(" RUNNING"); break;
    case CONGELADO: lcd.print("P"); lcd.print(puntoActual + 1); lcd.print(" FOTO & PAUSA"); break;
    case FINALIZADO: lcd.print(" ENSAYO COMPLETO"); lcd.setCursor(0, 1); lcd.print("    FIN OK     "); break;
  }
}

void actualizarLCDDinamico(long h, long m, long s) {
  if (estadoActual == CORRIENDO) {
    long msPatron = (millis() - tiempoBaseMiliseis - tiempoPausadoAcumulado) % 1000;
    lcd.setCursor(0, 1); lcd.print("T: ");
    if (h < 10) lcd.print("0"); lcd.print(h); lcd.print(":");
    if (m < 10) lcd.print("0"); lcd.print(m); lcd.print(":");
    if (s < 10) lcd.print("0"); lcd.print(s); lcd.print(".");
    if (msPatron < 100) lcd.print("0"); if (msPatron < 10) lcd.print("0"); lcd.print(msPatron / 100); 
  } 
  else if (estadoActual == CONGELADO) {
    long restanteSeg = (tiempoPausaMsConfigurado/1000) - ((millis() - inicioPausaMs) / 1000);
    if (restanteSeg < 0) restanteSeg = 0;
    lcd.setCursor(0, 1); lcd.print("FOTO/REG: ");
    if (restanteSeg < 10) lcd.print("0"); lcd.print(restanteSeg); lcd.print("s   ");
  }
}

void imprimirTiempoEnLcd(long h, long m, long s) {
  if (h < 10) lcd.print("0"); lcd.print(h); lcd.print(":");
  if (m < 10) lcd.print("0"); lcd.print(m); lcd.print(":");
  if (s < 10) lcd.print("0"); lcd.print(s);
}
