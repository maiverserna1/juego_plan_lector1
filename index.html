import React, { useMemo, useState, useEffect } from "react";

// Juego dinámico inspirado en "Los 7 hábitos de los adolescentes altamente efectivos"
// Foco: Hábito 1 – Ser proactivo y la "cuenta bancaria emocional/personal".
// ✔️ Sin dependencias externas (solo React + Tailwind en el entorno de vista previa).
// ✔️ Interfaz limpia, responsive, con feedback inmediato.
// ✔️ Baraja aleatoria de situaciones, progreso, depósitos/retiros y reflexión final.

// ======== Utilidades ========
const shuffle = (arr) => {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
};

// ======== Banco de situaciones ========
// Cada situación tiene dos caminos: proactivo y reactivo, con deltas y racionales formativos.
const SITUACIONES_BASE = [
  {
    id: 1,
    texto:
      "Un compañero te provoca e insulta frente a otros en clase.",
    proactivo: {
      etiqueta: "Respiras, pides hablar en privado y pones límites con respeto",
      delta: +25,
      razon: "Elegiste tu respuesta. No cediste tu poder al impulso ni a la presión social.",
    },
    reactivo: {
      etiqueta: "Respondes con insultos o golpes",
      delta: -30,
      razon: "Reaccionar te mete en problemas y daña relaciones. Pierdes control y credibilidad.",
    },
  },
  {
    id: 2,
    texto:
      "Tienes examen mañana y te invitan a una salida que durará hasta tarde.",
    proactivo: {
      etiqueta: "Planificas: estudias primero y negocias salir más tarde o menos tiempo",
      delta: +20,
      razon: "Priorizas lo importante y administras tu energía y tiempo.",
    },
    reactivo: {
      etiqueta: "Vas de una y dejas el estudio para después",
      delta: -20,
      razon: "Postergas lo clave. Mañana estarás cansado y con menos preparación.",
    },
  },
  {
    id: 3,
    texto:
      "Tus padres te piden colaborar con una tarea del hogar justo cuando jugabas.",
    proactivo: {
      etiqueta: "Acordás un horario y cumples; luego retomas el juego",
      delta: +15,
      razon: "Cumplir acuerdos construye confianza (depósito en la cuenta emocional).",
    },
    reactivo: {
      etiqueta: "Te quejas, discutes y no lo haces",
      delta: -15,
      razon: "Romper acuerdos retira de la cuenta emocional y genera conflicto.",
    },
  },
  {
    id: 4,
    texto:
      "Tu equipo de clase no avanza y la fecha de entrega se acerca.",
    proactivo: {
      etiqueta: "Propones un plan con tareas claras y fechas; lideras una reunión corta",
      delta: +25,
      razon: "Influyes en lo controlable y mueves al grupo a la acción.",
    },
    reactivo: {
      etiqueta: "Te quejas del equipo y esperas que alguien más lo resuelva",
      delta: -20,
      razon: "Te quedas en la zona de queja, sin responsabilidad ni resultados.",
    },
  },
  {
    id: 5,
    texto:
      "Cometes un error en una exposición.",
    proactivo: {
      etiqueta: "Reconoces el error con humor, aclaras y continúas",
      delta: +18,
      razon: "Asumes responsabilidad y sigues adelante: credibilidad + resiliencia.",
    },
    reactivo: {
      etiqueta: "Culpas al profe, a tus compañeros o a la tecnología",
      delta: -18,
      razon: "Culpar te quita poder de mejora y deteriora tu reputación.",
    },
  },
  {
    id: 6,
    texto:
      "Un amigo te cuenta un secreto personal.",
    proactivo: {
      etiqueta: "Respetas la confidencialidad y ayudas si lo necesita",
      delta: +22,
      razon: "Depositas confianza: integridad y apoyo genuino.",
    },
    reactivo: {
      etiqueta: "Lo cuentas a otros para ganar atención",
      delta: -28,
      razon: "Traicionas la confianza: retiro grande en la cuenta emocional.",
    },
  },
  {
    id: 7,
    texto:
      "Pierdes un partido/competencia y te sientes frustrado.",
    proactivo: {
      etiqueta: "Felicitas al rival y analizas qué mejorar",
      delta: +16,
      razon: "Mentalidad de crecimiento: conviertes el tropiezo en aprendizaje.",
    },
    reactivo: {
      etiqueta: "Buscas excusas y culpas a todos",
      delta: -16,
      razon: "Evitas aprender. La frustración dirige tus respuestas.",
    },
  },
  {
    id: 8,
    texto:
      "Tienes el celular lleno de notificaciones mientras haces tarea.",
    proactivo: {
      etiqueta: "Lo pones en modo enfoque/avión y divides el estudio en bloques",
      delta: +17,
      razon: "Proteges tu atención (tu activo más valioso).",
    },
    reactivo: {
      etiqueta: "Respondes cada mensaje de inmediato",
      delta: -14,
      razon: "La multitarea reduce la calidad y alarga el tiempo de estudio.",
    },
  },
  {
    id: 9,
    texto:
      "Un profesor te da una retroalimentación dura pero justa.",
    proactivo: {
      etiqueta: "Agradeces, preguntas cómo mejorar y haces un plan",
      delta: +19,
      razon: "Usas la crítica como palanca de crecimiento.",
    },
    reactivo: {
      etiqueta: "Te cierras y hablas mal del profe con tus amigos",
      delta: -19,
      razon: "Pierdes la oportunidad de crecer y deterioras la relación.",
    },
  },
  {
    id: 10,
    texto:
      "Te proponen copiar en un examen.",
    proactivo: {
      etiqueta: "Dices no, estudias lo posible y aceptas tu resultado",
      delta: +26,
      razon: "Coherencia con tus valores: integridad + autoestima.",
    },
    reactivo: {
      etiqueta: "Aceptas y dependes del truco",
      delta: -30,
      razon: "Riesgo académico y personal. Debilita tu carácter.",
    },
  },
  {
    id: 11,
    texto:
      "Se cancela una salida por lluvia y arruina tu plan.",
    proactivo: {
      etiqueta: "Propones un plan alterno (película, juegos, cocinar algo)",
      delta: +12,
      razon: "Flexibilidad: eliges tu actitud ante lo que no controlas.",
    },
    reactivo: {
      etiqueta: "Te amargas la tarde y discutes con todos",
      delta: -12,
      razon: "Entregas tu ánimo a las circunstancias.",
    },
  },
  {
    id: 12,
    texto:
      "Te equivocas con un amigo y notas que está dolido.",
    proactivo: {
      etiqueta: "Pides perdón sincero y reparas con acciones",
      delta: +24,
      razon: "Los depósitos reales incluyen disculpa + reparación.",
    },
    reactivo: {
      etiqueta: "Ignoras el tema esperando que se olvide",
      delta: -21,
      razon: "Las heridas no resueltas vacían la cuenta emocional.",
    },
  },
  {
    id: 13,
    texto:
      "Tienes poco tiempo y varias tareas pendientes.",
    proactivo: {
      etiqueta: "Haces una lista rápida y eliges lo más importante primero",
      delta: +18,
      razon: "Priorizar = avance con sentido, menos estrés.",
    },
    reactivo: {
      etiqueta: "Te paralizas y no empiezas nada",
      delta: -18,
      razon: "La inacción por agobio te deja sin resultados.",
    },
  },
  {
    id: 14,
    texto:
      "Ves a alguien nuevo solo en el descanso.",
    proactivo: {
      etiqueta: "Te acercas, te presentas e invitas a unirte",
      delta: +15,
      razon: "Empatía y liderazgo social: haces la diferencia.",
    },
    reactivo: {
      etiqueta: "Te quedas con tu grupo ignorando la situación",
      delta: -8,
      razon: "Oportunidad perdida de inclusión y amistad.",
    },
  },
  {
    id: 15,
    texto:
      "Descubres una noticia falsa viral en tu grupo.",
    proactivo: {
      etiqueta: "Verificas antes de compartir y aportas fuentes",
      delta: +20,
      razon: "Responsabilidad digital: proteges a tu comunidad.",
    },
    reactivo: {
      etiqueta: "La reenvías sin revisar",
      delta: -20,
      razon: "Propagas desinformación y pierdes confianza.",
    },
  },
  {
    id: 16,
    texto:
      "Alguien hace un comentario ofensivo sobre otra persona.",
    proactivo: {
      etiqueta: "Marcas el límite con respeto y cambias de tema",
      delta: +14,
      razon: "Defiendes valores sin agresión: influencia positiva.",
    },
    reactivo: {
      etiqueta: "Te ríes o te sumas",
      delta: -14,
      razon: "Normalizas lo dañino: retiro silencioso de la cuenta emocional.",
    },
  },
];

// ======== Componente principal ========
export default function JuegoBancoHabitos() {
  const RONDAS = 10; // número de situaciones por partida

  // Estado del juego
  const [mazo, setMazo] = useState([]); // baraja de situaciones
  const [indice, setIndice] = useState(0); // posición actual
  const [saldo, setSaldo] = useState(100); // saldo inicial
  const [depositos, setDepositos] = useState(0);
  const [retiros, setRetiros] = useState(0);
  const [historial, setHistorial] = useState([]); // para resumen final
  const [feedback, setFeedback] = useState(null); // {texto, delta, tipo}
  const [terminado, setTerminado] = useState(false);

  // Inicialización de partida
  useEffect(() => {
    nuevaPartida();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  const nuevaPartida = () => {
    const mezclado = shuffle(SITUACIONES_BASE).slice(0, RONDAS);
    setMazo(mezclado);
    setIndice(0);
    setSaldo(100);
    setDepositos(0);
    setRetiros(0);
    setHistorial([]);
    setFeedback(null);
    setTerminado(false);
  };

  const actual = mazo[indice];
  const progreso = useMemo(() => ((indice) / RONDAS) * 100, [indice]);

  const elegir = (tipo) => {
    if (!actual) return;
    const opcion = actual[tipo];
    const delta = opcion.delta;

    setSaldo((s) => s + delta);
    setHistorial((h) => [
      ...h,
      {
        id: actual.id,
        texto: actual.texto,
        eleccion: tipo,
        etiqueta: opcion.etiqueta,
        delta,
        razon: opcion.razon,
      },
    ]);

    if (delta >= 0) setDepositos((d) => d + 1);
    else setRetiros((r) => r + 1);

    setFeedback({
      texto: delta >= 0 ? "¡Bien! Depósito en tu cuenta personal." : "Ups, fue un retiro.",
      detalle: opcion.razon,
      delta,
      tipo,
    });

    // Avanza tras un breve intervalo para permitir leer feedback
    setTimeout(() => {
      setFeedback(null);
      const siguiente = indice + 1;
      if (siguiente >= RONDAS) {
        setTerminado(true);
      } else {
        setIndice(siguiente);
      }
    }, 1200);
  };

  // Mensaje final según saldo
  const resumenFinal = useMemo(() => {
    if (!terminado) return null;
    let titulo = "Balance saludable";
    let frase = "Se nota tu enfoque proactivo y tus depósitos constantes.";

    if (saldo >= 220) {
      titulo = "¡Cuenta en crecimiento!";
      frase = "Tu proactividad está fortaleciendo hábitos y relaciones.";
    } else if (saldo >= 150) {
      titulo = "Estás en buen camino";
      frase = "Vas tomando control de tus respuestas y priorizando lo importante.";
    } else if (saldo >= 90) {
      titulo = "Zona neutral";
      frase = "Hay avances, pero podrías elegir respuestas más proactivas.";
    } else {
      titulo = "Cuenta en riesgo";
      frase = "Revisa tus elecciones: cada momento es una oportunidad para mejorar.";
    }

    return { titulo, frase };
  }, [terminado, saldo]);

  return (
    <div className="min-h-screen w-full bg-gradient-to-b from-indigo-50 to-white flex items-center justify-center p-4">
      <div className="w-full max-w-3xl">
        {/* Header */}
        <header className="mb-4">
          <h1 className="text-2xl md:text-3xl font-bold text-indigo-900 tracking-tight">
            Banco de Hábitos: <span className="text-indigo-600">Ser Proactivo</span>
          </h1>
          <p className="text-sm md:text-base text-indigo-800/80 mt-1">
            Elige respuestas <strong>proactivas</strong> para hacer <em>depósitos</em> en tu cuenta personal. 
            Respuestas <strong>reactivas</strong> harán <em>retiros</em>. Saldo inicial: 100.
          </p>
        </header>

        {/* Panel superior: saldo y progreso */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-3 mb-4">
          <div className="bg-white rounded-2xl shadow p-4 border border-indigo-100">
            <p className="text-xs uppercase text-indigo-500 font-semibold">Saldo actual</p>
            <p className={`text-3xl font-extrabold ${saldo >= 100 ? 'text-emerald-600' : 'text-rose-600'}`}>{saldo}</p>
            <p className="text-xs text-gray-500">Cuenta bancaria emocional</p>
          </div>
          <div className="bg-white rounded-2xl shadow p-4 border border-indigo-100">
            <p className="text-xs uppercase text-indigo-500 font-semibold">Depósitos</p>
            <p className="text-3xl font-extrabold text-emerald-600">+{depositos}</p>
            <p className="text-xs text-gray-500">Acciones proactivas</p>
          </div>
          <div className="bg-white rounded-2xl shadow p-4 border border-indigo-100">
            <p className="text-xs uppercase text-indigo-500 font-semibold">Retiros</p>
            <p className="text-3xl font-extrabold text-rose-600">-{retiros}</p>
            <p className="text-xs text-gray-500">Respuestas reactivas</p>
          </div>
        </div>

        {/* Barra de progreso */}
        <div className="w-full bg-indigo-100 rounded-full h-3 mb-4 overflow-hidden">
          <div
            className="h-3 bg-indigo-500 transition-all duration-500"
            style={{ width: `${terminado ? 100 : progreso}%` }}
          />
        </div>

        {/* Contenido principal */}
        {!terminado ? (
          <div className="bg-white rounded-2xl shadow border border-indigo-100 p-5 md:p-6">
            <div className="flex items-center justify-between mb-3">
              <span className="text-xs font-semibold text-indigo-500 uppercase tracking-wider">
                Situación {Math.min(indice + 1, RONDAS)} de {RONDAS}
              </span>
              <button
                onClick={nuevaPartida}
                className="text-xs px-3 py-1 rounded-full bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-semibold"
                aria-label="Reiniciar partida"
              >
                Reiniciar
              </button>
            </div>

            <p className="text-lg md:text-xl font-semibold text-indigo-900 mb-4">
              {actual ? actual.texto : "Cargando..."}
            </p>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
              <button
                onClick={() => elegir("proactivo")}
                className="group text-left rounded-2xl border border-emerald-200 hover:border-emerald-300 bg-emerald-50 hover:bg-emerald-100 p-4 transition shadow-sm"
              >
                <p className="text-xs uppercase text-emerald-700 font-bold mb-1">Respuesta Proactiva</p>
                <p className="text-emerald-900 font-medium">{actual?.proactivo.etiqueta}</p>
                <p className="text-xs text-emerald-700/80 mt-2">Depósito: {actual?.proactivo.delta > 0 ? `+${actual?.proactivo.delta}` : actual?.proactivo.delta}</p>
              </button>

              <button
                onClick={() => elegir("reactivo")}
                className="group text-left rounded-2xl border border-rose-200 hover:border-rose-300 bg-rose-50 hover:bg-rose-100 p-4 transition shadow-sm"
              >
                <p className="text-xs uppercase text-rose-700 font-bold mb-1">Respuesta Reactiva</p>
                <p className="text-rose-900 font-medium">{actual?.reactivo.etiqueta}</p>
                <p className="text-xs text-rose-700/80 mt-2">Retiro: {actual?.reactivo.delta}</p>
              </button>
            </div>

            {feedback && (
              <div
                className={`mt-4 rounded-xl p-4 border text-sm ${
                  feedback.delta >= 0
                    ? "bg-emerald-50 border-emerald-200 text-emerald-900"
                    : "bg-rose-50 border-rose-200 text-rose-900"
                }`}
              >
                <p className="font-semibold">
                  {feedback.delta >= 0 ? "✅ Depósito" : "⚠️ Retiro"} {feedback.delta > 0 ? `(+${feedback.delta})` : `(${feedback.delta})`}
                </p>
                <p className="mt-1 opacity-90">{feedback.detalle}</p>
              </div>
            )}

            {/* Pie de tarjeta: mini recordatorio */}
            <div className="mt-5 text-xs text-gray-500">
              <p>
                <strong>Recordatorio del Hábito 1:</strong> Ser proactivo es elegir tu respuesta. 
                No reaccionas por impulso ni culpas al entorno; actúas según tus valores.
              </p>
            </div>
          </div>
        ) : (
          // Pantalla final
          <div className="bg-white rounded-2xl shadow border border-indigo-100 p-6">
            <div className="flex items-start justify-between gap-3">
              <div>
                <h2 className="text-2xl font-extrabold text-indigo-900">{resumenFinal?.titulo}</h2>
                <p className="text-indigo-800/80 mt-1">{resumenFinal?.frase}</p>
              </div>
              <button
                onClick={nuevaPartida}
                className="h-10 px-4 rounded-xl bg-indigo-600 text-white font-semibold hover:bg-indigo-700"
              >
                Jugar otra vez
              </button>
            </div>

            {/* KPIs */}
            <div className="grid grid-cols-1 md:grid-cols-3 gap-3 mt-5">
              <div className="bg-indigo-50 rounded-2xl p-4 border border-indigo-100">
                <p className="text-xs uppercase text-indigo-500 font-semibold">Saldo final</p>
                <p className={`text-3xl font-extrabold ${saldo >= 100 ? 'text-emerald-600' : 'text-rose-600'}`}>{saldo}</p>
              </div>
              <div className="bg-emerald-50 rounded-2xl p-4 border border-emerald-100">
                <p className="text-xs uppercase text-emerald-700 font-semibold">Depósitos</p>
                <p className="text-3xl font-extrabold text-emerald-700">+{depositos}</p>
              </div>
              <div className="bg-rose-50 rounded-2xl p-4 border border-rose-100">
                <p className="text-xs uppercase text-rose-700 font-semibold">Retiros</p>
                <p className="text-3xl font-extrabold text-rose-700">-{retiros}</p>
              </div>
            </div>

            {/* Historial */}
            <div className="mt-6">
              <p className="text-sm font-semibold text-indigo-900 mb-2">Tu historial de decisiones</p>
              <ul className="space-y-2 max-h-72 overflow-auto pr-1">
                {historial.map((h, i) => (
                  <li
                    key={`${h.id}-${i}`}
                    className={`rounded-xl p-3 border text-sm ${
                      h.delta >= 0
                        ? "bg-emerald-50 border-emerald-200 text-emerald-900"
                        : "bg-rose-50 border-rose-200 text-rose-900"
                    }`}
                  >
                    <p className="font-medium">Situación {i + 1}: {h.texto}</p>
                    <p className="opacity-90 mt-1">Elegiste: <span className="font-semibold">{h.eleccion === 'proactivo' ? 'Proactivo' : 'Reactivo'}</span> – {h.etiqueta}</p>
                    <p className="opacity-80">Impacto: {h.delta > 0 ? `+${h.delta}` : h.delta} | {h.razon}</p>
                  </li>
                ))}
              </ul>
            </div>

            {/* Sugerencias */}
            <div className="mt-6 rounded-2xl bg-indigo-50 p-4 border border-indigo-100">
              <p className="text-sm font-semibold text-indigo-900 mb-1">Siguiente paso sugerido</p>
              <p className="text-sm text-indigo-800/90">
                Identifica 1 situación real de tu día en la que puedas practicar una respuesta proactiva. 
                Escríbela, decide tu acción con anticipación y revisa tu "saldo emocional" al final del día.
              </p>
            </div>
          </div>
        )}

        {/* Pie */}
        <footer className="mt-6 text-center text-xs text-gray-500">
          <p>
            Hecho para plan lector – Hábito 1: Ser proactivo. 
            <span className="hidden md:inline"> | </span>
            <span className="block md:inline">Comparte esta vista en clase o envía el enlace a tus estudiantes.</span>
          </p>
        </footer>
      </div>
    </div>
  );
}
