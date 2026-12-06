// GasRuta · servidor de precios (paso 1). Requiere Node 18 o superior. Sin dependencias.
const http = require("http");
const fs = require("fs");
const path = require("path");

const PORT = process.env.PORT || 3000;
const API = "https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/";
const TTL = 30 * 60 * 1000; // el Ministerio actualiza varias veces al día; refrescamos cada 30 min
const FUENTE = "Ministerio para la Transición Ecológica y el Reto Demográfico / Ministerio de Industria y Turismo (geoportalgasolineras.es)";

let cache = { t: 0, fecha: "", lista: [] };

const num = (s) => {
  const n = parseFloat(String(s || "").replace(",", "."));
  return Number.isNaN(n) ? null : n;
};

async function cargar() {
  if (cache.lista.length && Date.now() - cache.t < TTL) return;
  const r = await fetch(API, {
    headers: { Accept: "application/json", "User-Agent": "Mozilla/5.0 GasRuta" },
  });
  if (!r.ok) throw new Error("El Ministerio respondió HTTP " + r.status);
  const j = await r.json();
  cache = {
    t: Date.now(),
    fecha: j.Fecha,
    lista: j.ListaEESSPrecio.map((e) => ({
      id: e.IDEESS,
      nombre: e["Rótulo"],
      direccion: e["Dirección"],
      localidad: e.Localidad,
      horario: e.Horario,
      lat: num(e.Latitud),
      lon: num(e["Longitud (WGS84)"]),
      diesel: num(e["Precio Gasoleo A"]),
      gasolina95: num(e["Precio Gasolina 95 E5"]),
    })).filter((e) => e.lat !== null && e.lon !== null),
  };
}

function km(lat1, lon1, lat2, lon2) {
  const rad = (x) => (x * Math.PI) / 180;
  const a =
    Math.sin(rad(lat2 - lat1) / 2) ** 2 +
    Math.cos(rad(lat1)) * Math.cos(rad(lat2)) * Math.sin(rad(lon2 - lon1) / 2) ** 2;
  return 12742 * Math.asin(Math.sqrt(a));
}

function json(res, code, obj) {
  res.writeHead(code, { "Content-Type": "application/json; charset=utf-8", "Access-Control-Allow-Origin": "*" });
  res.end(JSON.stringify(obj));
}

http.createServer(async (req, res) => {
  const u = new URL(req.url, "http://localhost");

  if (u.pathname === "/api/gasolineras") {
    const lat = parseFloat(u.searchParams.get("lat"));
    const lon = parseFloat(u.searchParams.get("lon"));
    const radio = Math.min(parseFloat(u.searchParams.get("radio") || "50"), 100);
    const comb = u.searchParams.get("combustible") === "gasolina95" ? "gasolina95" : "diesel";
    const orden = u.searchParams.get("orden") === "distancia" ? "distancia" : "precio";
    if (Number.isNaN(lat) || Number.isNaN(lon)) return json(res, 400, { error: "Faltan lat y lon" });
    try {
      await cargar();
    } catch (e) {
      if (!cache.lista.length) return json(res, 502, { error: String(e.message || e) });
    }
    const r = cache.lista
      .map((e) => ({ ...e, precio: e[comb], distanciaKm: km(lat, lon, e.lat, e.lon) }))
      .filter((e) => e.precio !== null && e.distanciaKm <= radio)
      .sort((a, b) => (orden === "precio" ? a.precio - b.precio : a.distanciaKm - b.distanciaKm));
    return json(res, 200, { fuente: FUENTE, fecha: cache.fecha, combustible: comb, radioKm: radio, total: r.length, gasolineras: r });
  }

  fs.readFile(path.join(__dirname, "index.html"), (err, data) => {
    if (err) { res.writeHead(404); return res.end("No encontrado"); }
    res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
    res.end(data);
  });
}).listen(PORT, () => console.log("GasRuta en http://localhost:" + PORT));
