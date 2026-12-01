<template>
  <div class="device-elmi-inverter">
    <openwb-base-heading>Einstellungen für ELMI Hub 400 PV</openwb-base-heading>
    <openwb-base-number-input
      title="Modbus ID"
      required
      :model-value="component.configuration.modbus_id"
      min="1"
      max="247"
      @update:model-value="updateConfiguration($event, 'configuration.modbus_id')"
    />
    <p>PV-Leistung aus Register 1068. Der Energiezählerstand wird aus der Leistung berechnet.</p>
  </div>
</template>

<script>
import ComponentConfigMixin from "../../ComponentConfigMixin.vue";

export default {
  name: "DeviceElmiInverter",
  mixins: [ComponentConfigMixin],
};
</script>
