`python3` `shapely.geometry import Polygon, Point, LinearRing` 

[shapely](https://shapely.readthedocs.io/en/latest/manual.html)
from geopy import distance
import paho.mqtt.client as mqtt
#import socket, time, netifaces,random
import time, json, string, time
import paho.mqtt.publish as publish

## Guardian Angel
me-return allert dengan memeriksa node's geo-location according to seted geolocation parameter berbentuk polygon. Terhubung dengan `WhatsappServer` via socket communication untuk membroadcast distress-message ke semua petugas
```
guardianAngel.py 
```