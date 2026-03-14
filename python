#Usuário digita a cidade que deseja rastrear o satélite
cidade = input("Digite a cidade para rastrear o satélite: ")

#converter cidade para coordenadas geográficas
from geopy.geocoders import Nominatim
from skyfield.api import Topos
geolocator = Nominatim(user_agent="sat_tracker")
location = geolocator.geocode(cidade)
lat = location.latitude
lon = location.longitude
observer = Topos(latitude_degrees=lat, longitude_degrees=lon) 

#Carregar satélites
from skyfield.api import load
satellites = load.tle_file('https://celestrak.com/NORAD/elements/stations.txt')
print(f"Rastreando satélites sobre {cidade}...")

#Calcular a passagem do satélite sobre a cidade
from skyfield.api import Topos
from datetime import datetime, timedelta
ts = load.timescale()
t0 = ts.now()
t1 = ts.utc(t0.utc_datetime() + timedelta(days=1))

prox_sat = None
prox_t = None

for sat in satellites:
    t, events = sat.find_events(observer, t0, t1, altitude_degrees=50)

    for ti, event in zip(t, events):

        # só considerar eventos futuros
        if ti.utc_datetime() > t0.utc_datetime():

            if prox_t is None or ti.utc_datetime() < prox_t.utc_datetime():
                prox_sat = sat
                prox_t = ti
                break  # Encontrou o próximo satélite, pode parar de verificar os eventos deste satélite
    if len(t) > 0:
        if prox_t is None or t[0].utc_datetime() < prox_t.utc_datetime():
            prox_sat = sat
            prox_t = t[0]

if prox_sat:
    satellite = prox_sat
    print(f"Próximo satélite visível sobre {cidade}: {satellite.name}")
    t0 = prox_t
else:    print(f"Nenhum satélite visível sobre {cidade} nas próximas 24 horas.")

hor_local = prox_t.utc_datetime() - timedelta(hours=3)  # Ajuste para horário de Brasília (UTC-3)

#Calcular a posição do satélite
from skyfield.api import EarthSatellite
topos = Topos(latitude_degrees=lat, longitude_degrees=lon)
t = ts.now()
geocentric = sat.at(prox_t)
subpoint = geocentric.subpoint()
print(f"próxima passagem do satélite sobre {cidade} dia: {hor_local} \nem coordenadas: {subpoint.latitude.degrees:.2f}°N {subpoint.longitude.degrees:.2f}°E\nse põe em {hor_local + timedelta(minutes=10)}")
