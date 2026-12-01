<template>
  <div class="device-elmi-bat">
    <openwb-base-heading>Einstellungen für ELMI Hub 400 Speicher</openwb-base-heading>
    <openwb-base-number-input
      title="Modbus ID"
      required
      :model-value="component.configuration.modbus_id"
      min="1"
      max="247"
      @update:model-value="updateConfiguration($event, 'configuration.modbus_id')"
    />
    <p>
      Die Steuerung setzt die Leistung am Netzanschlusspunkt, berechnet aus EVU-Leistung, Speicher-Istleistung und
      Speicher-Sollleistung. Sollwerte werden frühestens nach 11 Sekunden geschrieben; bei aktiver Steuerung wird der
      Heartbeat in jedem Regelzyklus erneuert. Der Regelzyklus muss kürzer als 30 Sekunden sein.
    </p>
    <p>
      Laut ELMI sind positive Grid-Sollwerte ab 5 kW und negative ab 10 kW vorgesehen; die Genauigkeit beträgt etwa ±500
      W. Kleine Sollwerte werden nicht automatisch auf diese Mindestleistungen erhöht. Die tatsächliche Umsetzung hängt
      von den Grenzen des Hub 400 ab.
    </p>
    <p>
      Der interne EMS-Plan bleibt aktiv. ELMI empfiehlt bei externer Steuerung ForceSOC_StartChg = 0 und End SOC = 100.
      Lade-/Entladegrenzen und Entladesperren im ELMI-Backend beachten. Bei Freigabe der Eigenregelung endet der
      Heartbeat; nach 30 Sekunden greift die konfigurierte Offline-Strategie. Diese kann den letzten Sollwert zunächst
      beibehalten.
    </p>
    <p>Energiezählerstände werden aus der gemessenen Leistung berechnet.</p>
  </div>
</template>

<script>
import ComponentConfigMixin from "../../ComponentConfigMixin.vue";

export default {
  name: "DeviceElmiBat",
  mixins: [ComponentConfigMixin],
};
</script>
