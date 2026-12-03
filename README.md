# 🔴 Pokédex y combate por turnos

Aplicación de escritorio en Python que consulta la PokéAPI, guarda tu colección en SQLite con SQLAlchemy y permite combatir por turnos.

## Características

- 🔍 **Búsqueda y Detalles en Vivo:** Consulta cualquier Pokémon por nombre para obtener su ID, dimensiones, tipo, estadísticas de vida (HP), ataque y detección de rareza (Legendario o Mítico).
- 🎲 **Modo Sorpresa (Gacha):** Selecciona de forma aleatoria un Pokémon entre el ID 1 y 1025 de la PokéAPI para descubrir nuevas especies.
- 🗄️ **Inventario Local con SQLAlchemy:** Almacena automáticamente los Pokémon descubiertos en una base de datos SQLite (`inventariopokemon.db`), permitiéndote gestionar tu caja de colección y vaciarla cuando desees.
- ⚔️ **Sistema de Combate por Turnos:** Ventana secundaria independiente (`CTkToplevel`) para enfrentar a tu Pokémon contra enemigos salvajes aleatorios con opciones de ataque rápido, ataque pesado con probabilidad de crítico, curación y registro dinámico de eventos en tiempo real.

## Instalación

```bash
git clone https://github.com/IamNotReal12/pokedex-customtkinter.git
cd pokedex-customtkinter
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecución

```bash
python PokedexApp.py
```

Necesita conexión a internet.

## Base de datos

La colección se guarda en la tabla `invepoke` de `inventariopokemon.db`:

```sql
SELECT Tipo_pokemon, COUNT(*) AS cantidad
FROM invepoke
GROUP BY Tipo_pokemon;
```

## Licencia

[MIT](LICENSE)
