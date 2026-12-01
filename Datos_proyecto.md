Avances:

(29/10) conexiones principales del proyecto

(03/11) recepción y modificación del código del proyecto más comienzo del ppt para NP1

(05/11) testeos con el código y sensores

(10/11) comienzo de modelado 3D

(12/11) armado y soldadura de proyecto

(17/11) comienzo de impresión 

(19/11) ensamblado de proyecto con carcasa 

(24/11) cambios al modelo 3D y reimpresión del modelo

paso1: // ============================================================
// Fundamentos de IoT 2026-2 · Semana 14 (2 al 6 de noviembre de 2026)
// P22 · Estacion de radiacion UV · Seccion P02
// Sensores: GY-ML8511 (UV, analogico) + modulo LDR (luz visible)
//
// PASO 1 — Lectura cruda, piso de oscuridad y prueba de desconexion
// ============================================================

// ---------- 1. Configuracion ----------
const uint8_t  PIN_UV       = 34;    // OUT del GY-ML8511 (ADC1_CH6)
const uint8_t  PIN_LDR      = 35;    // AO del modulo LDR  (ADC1_CH7)
const uint8_t  N_MUESTRAS   = 16;    // conversiones promediadas por lectura
const uint32_t PERIODO_MS  = 200;   // 5 lecturas por segundo
const bool     MODO_PLOTTER = true;   // true: Serial Plotter; false: Monitor

// ---------- 2. Estado interno (variables del Paso 1) ----------
uint32_t t_lectura = 0;   // ultima lectura
uint32_t n_lectura = 0;   // contador de lecturas desde el arranque

// ---------- 3. Funciones auxiliares ----------
uint32_t mVpromedio(uint8_t pin) {
  uint32_t suma = 0;
  for (uint8_t i = 0; i < N_MUESTRAS; i++) suma += analogReadMilliVolts(pin);
  return suma / N_MUESTRAS;
}

// ---------- 4. Programa ----------
void setup() {
  Serial.begin(115200);
  pinMode(PIN_UV, INPUT);    // GPIO 34-39: solo entrada y SIN pull interna
  pinMode(PIN_LDR, INPUT);
  if (!MODO_PLOTTER) {
    Serial.println();
    Serial.println("P22 - Paso 1 - lectura cruda UV + LDR (mV)");
    Serial.println("Tapen el sensor UV, acerquenlo a la ventana, suelten el cable OUT...");
  }
}

void loop() {
  if (millis() - t_lectura < PERIODO_MS) return;   // aun no toca
  t_lectura = millis();
  n_lectura++;

  uint32_t t0  = micros();
  uint32_t uv  = mVpromedio(PIN_UV);
  uint32_t ldr = mVpromedio(PIN_LDR);
  uint32_t dt  = micros() - t0;       // costo de las 2 x 16 conversiones

  if (MODO_PLOTTER) {
    Serial.printf("uv_mV:%lu ldr_mV:%lu\n", uv, ldr);
  } else {
    Serial.printf("[%8lu ms] #%5lu  UV=%4lu mV  LDR=%4lu mV  (conversion: %lu us)\n",

paso2: // ============================================================
// Fundamentos de IoT 2026-2 · Semana 14 (2 al 6 de noviembre de 2026)
// P22 · Estacion de radiacion UV · Seccion P02
//
// PASO 2 — Caracterizacion por condicion y calibracion de dos puntos
// Objetivo: medir 50 lecturas en cada condicion de luz, con media y
// dispersion, y obtener M_CAL y B_CAL para el paso 3.
//
// Se escribe una orden en el Monitor Serie (terminador "Nueva linea"):
//   o          sensor TAPADO con algo opaco      (punto 1: IUV = 0)
//   i          interior del laboratorio, lejos de ventanas
//   v          detras del vidrio de una ventana con sol
//   s          exterior, a la SOMBRA
//   d          exterior, SOL DIRECTO, sensor horizontal mirando al cielo
//   ref 9.5    indice UV oficial a la hora en que midieron 'd'
//   ?          resumen de lo medido hasta ahora
//
// REGLAS DE LA MEDICION (se declaran en el README ANTES de medir)
//   - El sensor va horizontal, mirando al cielo, en las 5 condiciones.
//     La salida depende del angulo: una inclinacion arruina el punto.
//   - La medicion 'd' se hace al aire libre, sin vidrio de por medio,
//     sin sombra parcial, y se anota la HORA exacta: el dato oficial se
//     busca para esa misma hora.
//   - El indice de referencia se toma de la red de la Direccion
//     Meteorologica de Chile (estacion mas cercana), no de una app.
//
// Mismo montaje que el paso 1. No se usan los LEDs.
// ============================================================

// ---------- 1. Configuracion ----------
const uint8_t  PIN_UV      = 34;
const uint8_t  PIN_LDR     = 35;
const uint8_t  N_MUESTRAS  = 16;    // conversiones por lectura (igual que paso 3)
const uint8_t  N_LECTURAS  = 50;    // lecturas por condicion
const uint32_t PERIODO_MS  = 100;   // 50 lecturas = 5 s por condicion

// ---------- 2. Estado interno ----------
bool     midiendo   = false;
char     cond_act   = 0;
uint8_t  n_act      = 0;
uint32_t t_lectura  = 0;
double   suma_uv = 0, suma2_uv = 0, suma_ldr = 0, suma2_ldr = 0;
uint32_t min_uv = 0, max_uv = 0;

// Resultados guardados por condicion: o, i, v, s, d
const char CONDS[] = { 'o', 'i', 'v', 's', 'd' };
const char* NOMBRES[] = { "tapado", "interior", "tras vidrio", "sombra", "sol directo" };
float    media_uv[5], desv_uv[5], media_ldr[5], desv_ldr[5];
bool     medida[5]  = { false, false, false, false, false };
float    iuv_ref    = -1;     // indice oficial ingresado con 'ref'

char     linea[24];           // orden que se esta escribiendo
uint8_t  n_linea    = 0;

// ---------- 3. Funciones auxiliares ----------
uint32_t mVpromedio(uint8_t pin) {
  uint32_t suma = 0;
  for (uint8_t i = 0; i < N_MUESTRAS; i++) suma += analogReadMilliVolts(pin);
  return suma / N_MUESTRAS;
}

int indiceCond(char c) {
  for (int k = 0; k < 5; k++) if (CONDS[k] == c) return k;
  return -1;
}

void calcularCalibracion() {
  int ko = indiceCond('o'), kd = indiceCond('d');
  if (!medida[ko] || !medida[kd] || iuv_ref < 0) {
    Serial.println("  Calibracion: faltan datos (se necesitan 'o', 'd' y 'ref').");
    return;
  }
  float delta = media_uv[kd] - media_uv[ko];
  if (delta < 50) {
    Serial.println("  Calibracion: 'd' y 'o' difieren menos de 50 mV. Estaba al sol directo?");
    return;
  }
  float m = iuv_ref / delta;
  float b = -m * media_uv[ko];
  Serial.println("  ---- CALIBRACION DE DOS PUNTOS ----");
  Serial.printf("  Punto 1: %.0f mV -> IUV 0     Punto 2: %.0f mV -> IUV %.1f\n",
                media_uv[ko], media_uv[kd], iuv_ref);
  Serial.printf("  const float M_CAL = %.5f;   // [IUV/mV]\n", m);
  Serial.printf("  const float B_CAL = %.2f;   // [IUV]\n", b);
  Serial.printf("  Dispersion a pleno sol: %.1f mV = %.2f IUV  -> la banda de histeresis debe superarla\n",
                desv_uv[kd], desv_uv[kd] * m);
  for (int k = 0; k < 5; k++) {
    if (medida[k]) Serial.printf("  %-12s -> IUV estimado %.1f\n", NOMBRES[k], m * media_uv[k] + b);
  }
}

void resumen() {
  Serial.println("  cond         UV media  UV desv   LDR media LDR desv  [mV]");
  for (int k = 0; k < 5; k++) {
    if (!medida[k]) continue;
    Serial.printf("  %-12s %7.0f  %7.1f   %7.0f  %7.1f\n",
                  NOMBRES[k], media_uv[k], desv_uv[k], media_ldr[k], desv_ldr[k]);
  }
  calcularCalibracion();
}

void iniciar(char c) {
  midiendo = true; cond_act = c; n_act = 0;
  suma_uv = suma2_uv = suma_ldr = suma2_ldr = 0;
  min_uv = 99999; max_uv = 0;
  Serial.printf("Midiendo '%s' (%u lecturas, %lu ms)... no muevan el sensor.\n",
                NOMBRES[indiceCond(c)], N_LECTURAS, N_LECTURAS * PERIODO_MS);
}

void terminar() {
  int k = indiceCond(cond_act);
  media_uv[k]  = suma_uv / N_LECTURAS;
  desv_uv[k]   = sqrt(max(0.0, suma2_uv / N_LECTURAS - (double)media_uv[k] * media_uv[k]));
  media_ldr[k] = suma_ldr / N_LECTURAS;
  desv_ldr[k]  = sqrt(max(0.0, suma2_ldr / N_LECTURAS - (double)media_ldr[k] * media_ldr[k]));
  medida[k]    = true;
  midiendo     = false;
  Serial.printf("  %-12s UV: media %.0f mV, desv %.1f mV, min %lu, max %lu | LDR: media %.0f mV, desv %.1f mV\n",
                NOMBRES[k], media_uv[k], desv_uv[k], min_uv, max_uv, media_ldr[k], desv_ldr[k]);
  Serial.printf("CSV;%s;%.0f;%.1f;%.0f;%.1f;%lu\n",
                NOMBRES[k], media_uv[k], desv_uv[k], media_ldr[k], desv_ldr[k], millis());
}

void procesar(char* s) {
  if (s[0] == 0) return;
  if (s[0] == '?') { resumen(); return; }
  if (strncmp(s, "ref", 3) == 0) {
    iuv_ref = atof(s + 3);
    Serial.printf("  Indice oficial de referencia: %.1f\n", iuv_ref);
    calcularCalibracion();
    return;
  }
  if (s[1] == 0 && indiceCond(s[0]) >= 0) {
    if (midiendo) { Serial.println("  Ya hay una medicion en curso."); return; }
    iniciar(s[0]);
    return;
  }
  Serial.println("  Orden no reconocida. Use o, i, v, s, d, ref <valor> o ?");
}

void leerOrden() {
  while (Serial.available() > 0) {
    char x = tolower(Serial.read());
    if (x == '\r') continue;
    if (x == '\n') { linea[n_linea] = 0; procesar(linea); n_linea = 0; }
    else if (n_linea < sizeof(linea) - 1) linea[n_linea++] = x;
  }
}

// ---------- 4. Programa ----------
void setup() {
  Serial.begin(115200);
  pinMode(PIN_UV, INPUT);
  pinMode(PIN_LDR, INPUT);
  Serial.println();
  Serial.println("P22 - Paso 2 - caracterizacion y calibracion");
  Serial.println("Ordenes: o i v s d | ref <indice oficial> | ?");
}

void loop() {
  leerOrden();
  if (!midiendo) return;
  if (millis() - t_lectura < PERIODO_MS) return;
  t_lectura = millis();

  uint32_t uv  = mVpromedio(PIN_UV);
  uint32_t ldr = mVpromedio(PIN_LDR);
  suma_uv  += uv;  suma2_uv  += (double)uv * uv;
  suma_ldr += ldr; suma2_ldr += (double)ldr * ldr;
  if (uv < min_uv) min_uv = uv;
  if (uv > max_uv) max_uv = uv;
  if (++n_act >= N_LECTURAS) terminar();
}

paso3: /* ==========================================================================
   FUNDAMENTOS DE IoT - 2do SEMESTRE 2026
   P22 - Estacion de radiacion UV - Semana 14 (2 al 6 de noviembre de 2026)
   PASO 3 - Maquina de estados del nodo UV (base de la NP1)
   Universidad Autonoma de Chile - Ingenieria Civil Informatica
   v1.0-P22 - 2026-2 - R. Rodriguez

   DE DONDE VIENE ESTE PROGRAMA
   Es el mismo esqueleto del sketch GT3 v1.5 que usaron los demas equipos:
   enum que ES el grafo, una sola funcion cambiar() que escribe el estado,
   lecturas temporizadas con millis(), un case por estado y las guardias
   globales (falla del sensor y paro) fuera del switch. Lo que cambia:
     - El DHT22 se reemplaza por el GY-ML8511 (UV, analogico) y un modulo
       LDR (luz visible, analogico o digital).
     - No hay ventilador, ni buzzer, ni OLED: los actuadores son dos LEDs
       que forman un semaforo (verde / verde+rojo / rojo).
     - No hay boton: el paro y el rearme llegan como comandos por el bus
       UART (monitor serie). El bus pasa a ser bidireccional.

   COMPONENTES
     GY-ML8511  3V3 -> 3V3   GND -> GND   EN -> 3V3   OUT -> GPIO 34
                VIN: NO se conecta (ver hoja de conexion)
                Pull-down de 100 k entre GPIO 34 y GND (OBLIGATORIA)
     Modulo LDR VCC -> 3V3   GND -> GND   AO -> GPIO 35  (o DO -> GPIO 35)
     LED verde  -> GPIO 32 con R de 220      LED rojo -> GPIO 33 con R de 220

   POR QUE LA PULL-DOWN DE 100 k EN EL GPIO 34
   Los GPIO 34 a 39 son solo de entrada y NO tienen pull-up ni pull-down
   interna. Si el cable OUT se suelta, el pin queda flotando y el ADC
   entrega cualquier valor, incluso uno "razonable". Con la pull-down, un
   cable suelto se lee como ~0 mV: muy por debajo del piso de oscuridad
   del ML8511 (~1000 mV). Eso convierte la desconexion en una condicion
   DETECTABLE. 100 k no carga la salida del amplificador del sensor.

   EL INDICE QUE ENTREGA ESTE NODO ES UNA ESTIMACION
   El ML8511 tiene su maximo de sensibilidad en 365 nm (UVA). El indice UV
   oficial pondera la radiacion con la curva de dano en la piel, que pesa
   mucho mas la UVB. Por eso la calibracion de dos puntos (oscuridad + sol
   contra el indice oficial) solo es valida cerca de la condicion en que
   se hizo. Prototipo educativo: no reemplaza el indice oficial ni sirve
   para decisiones de salud.

   CRITERIO DE VERIFICACION (como se cuando funciono)
   1. Al energizar, el monitor imprime el encabezado con umbrales y
      calibracion, y luego una linea de telemetria por segundo.
   2. Al pasar de la sombra al sol, el semaforo SUBE de inmediato.
   3. Al tapar el sensor a pleno sol, el semaforo NO baja enseguida: baja
      solo si la condicion se mantiene T_BAJADA_MS (la nube pasajera no es
      un cambio de estado). Durante esa espera, el comando P se atiende al
      instante: prueba de que no hay bloqueo.
   4. Al soltar el cable OUT, tras tres lecturas invalidas el nodo entra a
      ERROR_SEGURO: verde apagado y rojo intermitente.
   5. El comando R rearma solo si el sensor volvio a leer valido.
   ========================================================================== */

// ---------------------------------------------------------------------------
// 1. Configuracion  (EDITEN ESTA SECCION)
// ---------------------------------------------------------------------------
const uint8_t PIN_UV     = 34;   // OUT del GY-ML8511 (ADC1, solo entrada)
const uint8_t PIN_LDR    = 35;   // AO (o DO) del modulo LDR (ADC1, solo entrada)
const uint8_t PIN_LED_OK = 32;   // verde
const uint8_t PIN_LED_AL = 33;   // rojo
// Solo pines de ADC1 (GPIO 32 a 39): ADC2 deja de funcionar cuando se
// active el WiFi en la Unidad 3, y el codigo tendria que rehacerse.

// --- Modulo LDR (verificado en el paso 1) ---
// true : el modulo trae salida analogica AO (4 pines: VCC GND DO AO).
// false: el modulo solo trae DO (3 pines). Entonces la luz es si/no y el
//        umbral lo fija el potenciometro azul del modulo.
const bool LDR_ANALOGICO = true;
// En la mayoria de los modulos, MAS luz da MENOS tension en AO. Si en el
// paso 1 vieron lo contrario, cambien a false.
const bool LDR_MAS_LUZ_MENOS_MV = true;
// En los modulos con DO, el pin suele ir a LOW cuando hay luz.
const bool LDR_DO_LUZ_EN_BAJO = true;

// --- Calibracion del indice UV (dos puntos, paso 2) ---
// IUV = M_CAL * mV + B_CAL
//   Punto 1: sensor tapado (IUV = 0)              -> mV0
//   Punto 2: sol directo, sensor horizontal, a la hora del dato oficial
//            (IUV = IUV_ref)                    -> mV_sol
//   M_CAL = IUV_ref / (mV_sol - mV0)      B_CAL = -M_CAL * mV0
// Los valores de abajo son SUPUESTOS (1000 mV = IUV 0; 1600 mV = IUV 6).
// Reemplazarlos por los del paso 2 y poner CALIBRADO = true.
const float M_CAL      = 0.0100;  // [IUV/mV]
const float B_CAL      = -10.0;   // [IUV]
const bool  CALIBRADO  = false;   // true SOLO con M_CAL y B_CAL propios

// --- Umbrales del grafo (escala OMS que usa la Direccion Meteorologica) ---
// Bajo 0-2, moderado 3-5, alto 6-7, muy alto 8-10, extremo 11+.
// Histeresis: la banda (0,5) debe ser MAYOR que la dispersion del indice
// medida en el paso 2 a pleno sol. Si su dispersion es mayor, ensanchen.
const float IUV_MOD_ON   = 3.0;   // entra a MODERADO
const float IUV_MOD_OFF  = 2.5;   // vuelve a BAJO
const float IUV_ALTO_ON  = 6.0;   // entra a ALTO
const float IUV_ALTO_OFF = 5.5;   // vuelve a MODERADO

// Luz visible relativa [%], para distinguir el dia de la noche.
const float LUZ_NOCHE = 10.0;     // bajo esto (sostenido) -> NOCHE
const float LUZ_DIA   = 20.0;     // sobre esto -> de NOCHE a UV_BAJO

// Ventana electrica valida del ML8511. Fuera de ella, la lectura NO es UV:
// bajo V_MIN, cable suelto, EN sin conectar o sensor sin alimentacion;
// sobre V_MAX, cortocircuito a 3V3 o saturacion. Ajustar V_MIN mirando el
// piso de oscuridad de SU ejemplar en el paso 1 (deben quedar >= 200 mV
// de margen bajo ese piso).
const uint32_t V_MIN_VALIDO_MV = 700;
const uint32_t V_MAX_VALIDO_MV = 3000;

const uint32_t PERIODO_LECTURA_MS = 1000;  // una lectura por segundo
const uint8_t  N_MUESTRAS         = 16;    // conversiones promediadas por lectura
const uint8_t  N_MEDIA            = 5;     // media movil sobre las lecturas (GT1)
const uint8_t  MAX_INVALIDAS      = 3;     // persistencia antes de declarar falla
// Tiempo que una condicion de BAJADA debe sostenerse para bajar de estado.
// Subir es inmediato (avisar rapido es lo seguro); bajar es lento (una nube
// de 10 s no debe decirle a nadie que ya puede estar al sol). 20 s sirven
// para la demostracion; en una instalacion real serian minutos.
const uint32_t T_BAJADA_MS        = 20000;
const bool     TELEMETRIA         = true;  // false silencia la linea periodica

// ---------------------------------------------------------------------------
// 2. Maquina de estados: el enum ES el grafo
// ---------------------------------------------------------------------------
enum Estado : uint8_t { NOCHE, UV_BAJO, UV_MODERADO, UV_ALTO, ERROR_SEGURO };

Estado   estado     = UV_BAJO;
uint32_t t_entrada  = 0;    // millis() al ENTRAR al estado vigente
uint32_t t_lectura  = 0;    // ultima lectura de los sensores
uint32_t t_cond     = 0;    // desde cuando se cumple la condicion de bajada
uint32_t uv_mV      = 0;    // ultima lectura cruda del ML8511 [mV]
float    iuv_crudo  = 0;    // indice de la ultima lectura valida, sin filtrar
float    indice     = 0;    // indice filtrado (media movil): ESTE decide
float    luz        = 0;    // luz visible relativa [%]
uint8_t  invalidas  = 0;    // lecturas invalidas consecutivas
float    ventana[N_MEDIA];  // ultimas lecturas validas, para la media movil
uint8_t  n_ventana  = 0;    // cuantas posiciones de la ventana tienen dato
uint8_t  i_ventana  = 0;    // donde se escribe la proxima

// Nombre legible de cada estado: el monitor debe leerse sin traducir numeros.
const char* nombreEstado(Estado e) {
  switch (e) {
    case NOCHE:        return "NOCHE";
    case UV_BAJO:      return "UV_BAJO";
    case UV_MODERADO:  return "UV_MODERADO";
    case UV_ALTO:      return "UV_ALTO";
    case ERROR_SEGURO: return "ERROR_SEGURO";
  }
  return "?";
}

// Lo que muestran los LEDs en cada estado (para la telemetria).
const char* nombreLeds(Estado e) {
  switch (e) {
    case NOCHE:        return "latido";
    case UV_BAJO:      return "verde";
    case UV_MODERADO:  return "verde+rojo";
    case UV_ALTO:      return "rojo";
    case ERROR_SEGURO: return "rojo-int";
  }
  return "?";
}

// Unica funcion que escribe 'estado': toda flecha del grafo pasa por aqui,
// y el estado nuevo siempre parte con sus temporizadores en cero.
void cambiar(Estado e, const char* motivo) {
  Serial.printf("[%8lu ms] TRANSICION: %s -> %s   (%s)\n",
                millis(), nombreEstado(estado), nombreEstado(e), motivo);
  estado    = e;
  t_entrada = millis();
  t_cond    = millis();   // la espera de bajada parte de cero en cada estado
}

// ---------------------------------------------------------------------------
// 3. Entradas y salidas (funciones cortas, ninguna espera)
// ---------------------------------------------------------------------------
void telemetria();   // prototipo: leerSensores() la llama antes de su definicion

// Promedio de N conversiones seguidas. analogReadMilliVolts() ya aplica la
// correccion de fabrica del ADC de ESA placa: no hay que convertir a mano.
// Las 16 conversiones tardan menos de 1 ms (lo miden en el paso 1): no es
// una espera de logica, es el costo de una medicion.
uint32_t mVpromedio(uint8_t pin) {
  uint32_t suma = 0;
  for (uint8_t i = 0; i < N_MUESTRAS; i++) suma += analogReadMilliVolts(pin);
  return suma / N_MUESTRAS;
}

// Luz visible relativa [%]. No es lux: no hay patron de luz en el
// laboratorio. Sirve para comparar, no para informar una magnitud.
float leerLuz() {
  if (!LDR_ANALOGICO) {
    bool hay_luz = (digitalRead(PIN_LDR) == LOW) == LDR_DO_LUZ_EN_BAJO;
    return hay_luz ? 100.0 : 0.0;
  }
  float pct = mVpromedio(PIN_LDR) * 100.0 / 3300.0;
  if (LDR_MAS_LUZ_MENOS_MV) pct = 100.0 - pct;
  return constrain(pct, 0.0f, 100.0f);
}

// Lee ambos sensores respetando su periodo. Una lectura fuera de la ventana
// electrica aislada no es falla: se cuenta (persistencia) y la falla se
// declara en el lazo principal, igual que el NaN del DHT en la GT3.
void leerSensores() {
  if (millis() - t_lectura < PERIODO_LECTURA_MS) return;   // aun no toca
  t_lectura = millis();

  luz   = leerLuz();
  uv_mV = mVpromedio(PIN_UV);

  if (uv_mV < V_MIN_VALIDO_MV || uv_mV > V_MAX_VALIDO_MV) {
    invalidas++;                // el indice anterior se conserva, pero ya no
  } else {                      // se actualiza: la guardia decidira
    invalidas = 0;
    iuv_crudo = M_CAL * uv_mV + B_CAL;
    if (iuv_crudo < 0) iuv_crudo = 0;   // bajo el piso de oscuridad: ruido,
                                        // no existe un indice negativo
    // Media movil de N_MEDIA lecturas validas (GT1). Al arrancar promedia
    // las que haya: no espera a llenar la ventana para decidir.
    ventana[i_ventana] = iuv_crudo;
    i_ventana = (i_ventana + 1) % N_MEDIA;
    if (n_ventana < N_MEDIA) n_ventana++;
    float suma = 0;
    for (uint8_t i = 0; i < n_ventana; i++) suma += ventana[i];
    indice = suma / n_ventana;
  }

  if (TELEMETRIA) telemetria();   // una linea por lectura, cada 1 s
}

// Linea periodica: lo que mide, en que estado esta y que muestran los LEDs.
// Se imprime junto con la lectura, no en cada vuelta del lazo.
void telemetria() {
  if (invalidas > 0) {
    Serial.printf("[%8lu ms] UV=%4lu mV  FUERA DE VENTANA                    luz=%3.0f%% | %-12s | LED=%-10s | invalidas=%u\n",
                  millis(), uv_mV, luz, nombreEstado(estado), nombreLeds(estado), invalidas);
    return;
  }
  Serial.printf("[%8lu ms] UV=%4lu mV  IUV=%4.1f (crudo %4.1f)  luz=%3.0f%% | %-12s | LED=%-10s | invalidas=%u\n",
                millis(), uv_mV, indice, iuv_crudo, luz,
                nombreEstado(estado), nombreLeds(estado), invalidas);
}

// Comandos por el bus UART (monitor serie, terminador "Nueva linea").
// Reemplazan al boton de la GT3: P = paro, R = rearme, ? = ayuda.
// Lee lo que haya llegado SIN esperar y devuelve la primera letra util
// (o 0 si no llego nada). Se llama UNA vez por vuelta del lazo.
char comando() {
  char c = 0;
  while (Serial.available() > 0) {
    char x = toupper(Serial.read());
    if (c == 0 && x != '\n' && x != '\r' && x != ' ') c = x;
  }
  return c;
}

void ayuda() {
  Serial.println("Comandos: P = paro (a ERROR_SEGURO)   R = rearme   ? = esta ayuda");
}

void leds(bool ok, bool alerta) {
  digitalWrite(PIN_LED_OK, ok ? HIGH : LOW);
  digitalWrite(PIN_LED_AL, alerta ? HIGH : LOW);
}
// Patrones derivados de millis(): parpadean sin bloquear.
bool latido()       { return (millis() % 2000) < 60; }   // destello cada 2 s
bool intermitente() { return (millis() / 250) % 2; }     // 2 Hz

// Devuelve true cuando 'cond' lleva T_BAJADA_MS siendo verdadera SIN
// interrupcion. Si la condicion se rompe un instante, la cuenta reinicia.
// Se llama a lo mas UNA vez por vuelta, desde el case del estado vigente;
// cambiar() reinicia la cuenta al entrar a cada estado.
bool sostenida(bool cond) {
  if (!cond) { t_cond = millis(); return false; }
  return millis() - t_cond >= T_BAJADA_MS;
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_UV, INPUT);      // GPIO 34: sin pull interna; la pone el
  pinMode(PIN_LDR, INPUT);     // circuito (100 k a GND)
  pinMode(PIN_LED_OK, OUTPUT);
  pinMode(PIN_LED_AL, OUTPUT);
  leds(false, false);

  // Encabezado de arranque: deja constancia de que el equipo REINICIO y de
  // con que umbrales y calibracion esta corriendo.
  Serial.println();
  Serial.println("========================================================");
  Serial.println(" Estacion UV P22 - Paso 3 (FSM) - Fundamentos de IoT");
  Serial.printf(" Umbrales IUV: MOD %.1f/%.1f   ALTO %.1f/%.1f   (sube/baja)\n",
                IUV_MOD_ON, IUV_MOD_OFF, IUV_ALTO_ON, IUV_ALTO_OFF);
  Serial.printf(" Luz: NOCHE < %.0f %%   DIA > %.0f %%   LDR %s\n",
                LUZ_NOCHE, LUZ_DIA, LDR_ANALOGICO ? "analogico (AO)" : "digital (DO)");
  Serial.printf(" Calibracion: IUV = %.5f * mV %+.2f   %s\n", M_CAL, B_CAL,
                CALIBRADO ? "(propia, paso 2)" : "*** SUPUESTA: SIN CALIBRAR ***");
  Serial.printf(" Ventana valida: %lu a %lu mV   Falla: %u invalidas seguidas\n",
                V_MIN_VALIDO_MV, V_MAX_VALIDO_MV, MAX_INVALIDAS);
  Serial.printf(" Lectura cada %lu ms (%u conversiones, media movil N=%u)   Bajada sostenida %lu ms\n",
                PERIODO_LECTURA_MS, N_MUESTRAS, N_MEDIA, T_BAJADA_MS);
  Serial.println(" PROTOTIPO EDUCATIVO: indice estimado, no reemplaza el oficial.");
  ayuda();
  Serial.println("========================================================");

  t_lectura = millis() - PERIODO_LECTURA_MS;   // la primera lectura es inmediata
  leerSensores();
  cambiar(UV_BAJO, "arranque");
}

// ---------------------------------------------------------------------------
// 4. Lazo principal: un case por estado, nada de logica de estados fuera
// ---------------------------------------------------------------------------
void loop() {
  leerSensores();                    // cada 1 s, temporizado con millis(), sin esperas
  char cmd = comando();              // una vez por vuelta, sin esperar
  if (cmd == '?') ayuda();

  switch (estado) {

    case NOCHE:                                      // sin sol: nada que avisar
      leds(latido(), false);                         // el destello dice "estoy vivo"
      if      (indice >= IUV_MOD_ON) cambiar(ERROR_SEGURO, "imposible: UV sin luz visible");
      else if (luz >= LUZ_DIA)       cambiar(UV_BAJO, "luz >= LUZ_DIA");
      break;

    case UV_BAJO:                                    // verde: exposicion baja
      leds(true, false);
      if      (indice >= IUV_MOD_ON)        cambiar(UV_MODERADO, "IUV >= MOD_ON");
      else if (sostenida(luz < LUZ_NOCHE))  cambiar(NOCHE, "luz < LUZ_NOCHE sostenida");
      break;

    case UV_MODERADO:                                // verde + rojo: "amarillo"
      leds(true, true);
      if      (indice >= IUV_ALTO_ON)              cambiar(UV_ALTO, "IUV >= ALTO_ON");
      else if (sostenida(indice <= IUV_MOD_OFF))   cambiar(UV_BAJO, "IUV <= MOD_OFF sostenido (histeresis)");
      break;

    case UV_ALTO:                                    // rojo: exposicion alta
      leds(false, true);
      if (sostenida(indice <= IUV_ALTO_OFF))  cambiar(UV_MODERADO, "IUV <= ALTO_OFF sostenido (histeresis)");
      break;

    case ERROR_SEGURO:                               // sin dato confiable
      leds(false, intermitente());                   // el verde NUNCA: sin dato no
                                                     // se puede decir "seguro"
      if (cmd == 'R') {
        if (invalidas == 0) cambiar(UV_BAJO, "comando: REARME");
        else Serial.println("REARME RECHAZADO: el sensor UV sigue fuera de ventana");
      }
      break;
  }

  // La falla del sensor y el paro se evaluan FUERA del switch: aplican en
  // cualquier estado operativo y se atienden en cada vuelta, incluso
  // durante una espera de bajada (es la prueba de que no hay bloqueo).
  if (estado != ERROR_SEGURO) {
    if      (invalidas >= MAX_INVALIDAS) cambiar(ERROR_SEGURO, "sensor UV: 3 lecturas fuera de ventana");
    else if (cmd == 'P')                 cambiar(ERROR_SEGURO, "comando: PARO");
  }
}

mqtt: #include <WiFi.h>
#include <PubSubClient.h>
#include "config.h"

WiFiClient espClient;
PubSubClient mqttClient(espClient);

const uint32_t REINTENTO_MS = 3000;
const uint32_t PUBLICAR_MS  = 2000;

uint32_t tReintento = 0;
uint32_t tPublicar  = 0;

void mantenerConexion() {
  if (WiFi.status() != WL_CONNECTED) {
    if (millis() - tReintento >= REINTENTO_MS) {
      tReintento = millis();
      if (WiFi.mode(WIFI_STA) && WiFi.begin(WIFI_SSID, WIFI_PASS)) {
      }
    }
    return;
  }

  if (!mqttClient.connected()) {
    if (millis() - tReintento >= REINTENTO_MS) {
      tReintento = millis();
      mqttClient.connect(CLIENT_ID, MQTT_USER, MQTT_PASS, TOPICO_ESTADO, 1, true, "offline");
      if (mqttClient.connected()) {
        mqttClient.publish(TOPICO_ESTADO, "online", true);
      }
    }
  }
}

void publicarDato(const char* variable, float valor, const char* unidad) {
  if (!mqttClient.connected()) return;
  char payload[128];
  snprintf(payload, sizeof(payload),
           "{\"nodo\":\"%s\",\"variable\":\"%s\",\"valor\":%.2f,\"unidad\":\"%s\"}",
           CLIENT_ID, variable, valor, unidad);
  mqttClient.publish(TOPICO_DATOS, payload);
}

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  mqttClient.setServer(MQTT_BROKER, MQTT_PORT);
}

void loop() {
  mantenerConexion();
  if (mqttClient.connected()) {
    mqttClient.loop();
  }

  if (millis() - tPublicar >= PUBLICAR_MS) {
    tPublicar = millis();
    float iuvEjemplo = 4.2f;
    publicarDato("iuv", iuvEjemplo, "IUV");
  }
}
                  millis(), n_lectura, uv, ldr, dt);
  }
}
