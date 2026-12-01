<template>
  <div class="device-elmi-counter">
    <openwb-base-heading>Einstellungen für ELMI Hub 400 Zähler</openwb-base-heading>
    <openwb-base-number-input
      title="Modbus ID"
      required
      :model-value="component.configuration.modbus_id"
      min="1"
      max="247"
      @update:model-value="updateConfiguration($event, 'configuration.modbus_id')"
    />
    <p>
      Dieser Zähler zeigt den AC-Messpunkt des Hub 400. Nur als EVU-Zähler verwenden, wenn dieser Messpunkt dem
      Netzanschlusspunkt der Anlage entspricht. Energiezählerstände werden aus der Leistung berechnet. Die Dokumentation
      liefert keine phasenweisen Wirkleistungen und keine phasenweisen Stromrichtungen; die Stromrichtung wird aus der
      Gesamtleistung abgeleitet.
    </p>
  </div>
</template>

<script>
import ComponentConfigMixin from "../../ComponentConfigMixin.vue";

export default {
  name: "DeviceElmiCounter",
  mixins: [ComponentConfigMixin],
};
</script>
