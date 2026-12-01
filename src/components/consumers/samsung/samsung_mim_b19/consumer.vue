<template>
  <div class="consumer-samsung-mim-b19">
    <openwb-base-heading> Samsung MIM-B19N / MIM-B19NT </openwb-base-heading>
    <openwb-base-alert subtype="info">
      Anschluss über ein Modbus-TCP/RTU-Gateway (RS485: 9600 Baud, 8E1). Für die elektrische Leistungsmessung ist ein
      separater Zähler erforderlich. Ein/Aus schaltet den ausgewählten Betrieb direkt, keine SG-Ready-Empfehlung.
    </openwb-base-alert>
    <openwb-base-text-input
      title="IP oder Hostname des Modbus-Gateways"
      subtype="host"
      required
      :model-value="consumer.configuration.ip_address"
      @update:model-value="updateConfiguration($event, 'configuration.ip_address')"
    />
    <openwb-base-number-input
      title="Port"
      required
      :min="1"
      :max="65535"
      :model-value="consumer.configuration.port"
      @update:model-value="updateConfiguration($event, 'configuration.port')"
    />
    <openwb-base-number-input
      title="Modbus-ID des MIM-Moduls"
      required
      :min="1"
      :max="247"
      :model-value="consumer.configuration.modbus_id"
      @update:model-value="updateConfiguration($event, 'configuration.modbus_id')"
    />
    <openwb-base-number-input
      title="Innengeräteadresse"
      required
      :min="0"
      :max="47"
      :model-value="consumer.configuration.indoor_unit"
      @update:model-value="updateConfiguration($event, 'configuration.indoor_unit')"
    />
    <openwb-base-select-input
      title="Zu steuernder Betrieb"
      :options="[
        { value: 'heating', text: 'Heizen/Kühlen Ein/Aus' },
        { value: 'hot_water', text: 'Warmwasser Ein/Aus' },
      ]"
      :model-value="consumer.configuration.control"
      @update:model-value="updateConfiguration($event, 'configuration.control')"
    />
    <openwb-base-alert subtype="info">
      Heiz-/Kühlmodus und Solltemperaturen werden an der Samsung-Regelung eingestellt. Temperaturreihenfolge: Rücklauf,
      Vorlauf, Warmwasserspeicher.
    </openwb-base-alert>
  </div>
</template>

<script>
import ConsumerConfigMixin from "../../ConsumerConfigMixin.vue";

export default {
  name: "ConsumerSamsungMimB19",
  mixins: [ConsumerConfigMixin],
};
</script>
