# Ecopower Dynamic Prices

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration)

A Home Assistant integration that calculates real electricity prices for Ecopower customers in Belgium, including all taxes, fees, and supplier margins.

## Table of Contents

- [Features](#features)
- [Charts](#charts)
- [Installation](#installation)
  - [HACS (Recommended)](#hacs-recommended)
  - [Manual Installation](#manual-installation)
- [Configuration](#configuration)
- [Supported Source Integrations](#supported-source-integrations)
- [Entities Created](#entities-created)
  - [Sensors](#sensors)
  - [Number Entities (Editable)](#number-entities-editable)
- [Price Formulas](#price-formulas)
  - [Consumption Price](#consumption-price)
  - [Injection Price](#injection-price)
- [Sensor Attributes](#sensor-attributes)
- [Example ApexCharts Card](#example-apexcharts-card)
- [License](#license)
- [Contributing](#contributing)

## Features

- **Parses existing price sensors** from EPEX Spot or Energi Data Service integrations
- **Calculates consumption prices** with all Belgian energy costs and Ecopower margins
- **Calculates injection prices** with Ecopower deductions
- **Editable cost parameters** via number entities - change values at runtime
- **Full price arrays** in sensor attributes for easy charting with ApexCharts
- **Multiple instances** supported - track different source sensors with separate configurations

## Charts

### Consumption (today)

Example ApexCharts card showing today's consumption prices with color-coded thresholds (green for low, orange for medium, red for high prices):

![Consumption prices chart](images/chart-consumption-prices.png)

```yaml
type: custom:apexcharts-card
grid_options:
  columns: full
graph_span: 24h00m
experimental:
  color_threshold: true
header:
  title: Consumption Prices (Today)
  show: true
  show_states: true
span:
  start: day
now:
  show: true
  label: now
  color: darkblue
series:
  - entity: sensor.ecopower_energi_consumption_price
    type: column
    name: Consumption Price
    extend_to: end
    unit: €/kWh
    float_precision: 4
    yaxis_id: Price
    show:
      in_header: before_now
      extremas: true
      header_color_threshold: true
    color_threshold:
      - value: 0.15
        color: "#99CC00"
      - value: 0.25
        color: "#ed8c0e"
      - value: 0.35
        color: "#e22904"
    data_generator: |
      const data = entity.attributes.data;
      if (!data) {
        console.log("ApexCharts: No 'data' attribute found!");
        return [];
      }
      return data
        .filter(entry => entry.start_time && entry.price_per_kwh !== undefined)
        .map(entry => [new Date(entry.start_time).getTime(), entry.price_per_kwh]);
    group_by:
      func: avg
      duration: 15min
yaxis:
  - id: Price
    decimals: 4
    apex_config:
      title:
        text: €/kWh
      tickAmount: 5
apex_config:
  legend:
    show: true
  tooltip:
    x:
      show: true
      format: HH:mm
```

### Injection (today)

Example ApexCharts card showing today's injection prices with color-coded thresholds (red for negative/low, orange for medium, green for high prices):

![Injection prices chart](images/chart-injection-prices.png)

```yaml
type: custom:apexcharts-card
grid_options:
  columns: full
graph_span: 24h00m
experimental:
  color_threshold: true
header:
  title: Injection Prices (Today)
  show: true
  show_states: true
span:
  start: day>?"|
now:
  show: true
  label: now
  color: darkblue
series:
  - entity: sensor.ecopower_energi_injection_price
    type: column
    name: Injection Price
    extend_to: end
    unit: €/kWh
    float_precision: 4
    yaxis_id: Price
    show:
      in_header: before_now
      extremas: true
      header_color_threshold: true
    color_threshold:
      - value: 0.00
        color: "#e22904"
      - value: 0.05
        color: "#ed8c0e"
      - value: 0.10
        color: "#99CC00"
    data_generator: |
      const data = entity.attributes.data;
      if (!data) {
        console.log("ApexCharts: No 'data' attribute found!");
        return [];
      }
      return data
        .filter(entry => entry.start_time && entry.price_per_kwh !== undefined)
        .map(entry => [new Date(entry.start_time).getTime(), entry.price_per_kwh]);
    group_by:
      func: avg
      duration: 15min
yaxis:
  - id: Price
    decimals: 4
    apex_config:
      title:
        text: €/kWh
      tickAmount: 5
apex_config:
  legend:
    show: true
  tooltip:
    x:
      show: true
      format: HH:mm
```

### Consumption (tomorrow)

Example ApexCharts card showing tomorrow's consumption prices with color-coded thresholds (green for low, orange for medium, red for high prices):

![Consumption prices chart (tomorrow)](images/chart-consumption-prices-tomorrow.png)

```yaml
type: custom:apexcharts-card
grid_options:
  columns: full
graph_span: 24h00m
experimental:
  color_threshold: true
header:
  title: Consumption Prices (Tomorrow)
  show: true
  show_states: true
span:
  start: day
  offset: +1d
now:
  show: false
series:
  - entity: sensor.ecopower_energi_consumption_price
    type: column
    name: Consumption Price
    extend_to: end
    unit: €/kWh
    float_precision: 4
    yaxis_id: Price
    show:
      extremas: true
      header_color_threshold: true
    color_threshold:
      - value: 0.15
        color: "#99CC00"
      - value: 0.25
        color: "#ed8c0e"
      - value: 0.35
        color: "#e22904"
    data_generator: |
      const data = entity.attributes.raw_tomorrow;
      if (!data || data.length === 0) {
        console.log("ApexCharts: No 'raw_tomorrow' attribute found or empty!");
        return [];
      }
      return data
        .filter(entry => entry.hour && entry.price !== undefined)
        .map(entry => [new Date(entry.hour).getTime(), entry.price]);
    group_by:
      func: avg
      duration: 15min
yaxis:
  - id: Price
    decimals: 4
    apex_config:
      title:
        text: €/kWh
      tickAmount: 5
apex_config:
  legend:
    show: true
  tooltip:
    x:
      show: true
      format: HH:mm
```

### Injection (tomorrow)

Example ApexCharts card showing tomorrow's injection prices with color-coded thresholds (red for negative/low, orange for medium, green for high prices):

![Injection prices chart (tomorrow)](images/chart-injection-prices-tomorrow.png)

```yaml
type: custom:apexcharts-card
grid_options:
  columns: full
graph_span: 24h00m
experimental:
  color_threshold: true
header:
  title: Injection Prices (Tomorrow)
  show: true
  show_states: true
span:
  start: day
  offset: +1d
now:
  show: false
series:
  - entity: sensor.ecopower_energi_injection_price
    type: column
    name: Injection Price
    extend_to: end
    unit: €/kWh
    float_precision: 4
    yaxis_id: Price
    show:
      extremas: true
      header_color_threshold: true
    color_threshold:
      - value: 0.00
        color: "#e22904"
      - value: 0.05
        color: "#ed8c0e"
      - value: 0.10
        color: "#99CC00"
    data_generator: |
      const data = entity.attributes.raw_tomorrow;
      if (!data || data.length === 0) {
        console.log("ApexCharts: No 'raw_tomorrow' attribute found or empty!");
        return [];
      }
      return data
        .filter(entry => entry.hour && entry.price !== undefined)
        .map(entry => [new Date(entry.hour).getTime(), entry.price]);
    group_by:
      func: avg
      duration: 15min
yaxis:
  - id: Price
    decimals: 4
    apex_config:
      title:
        text: €/kWh
      tickAmount: 5
apex_config:
  legend:
    show: true
  tooltip:
    x:
      show: true
      format: HH:mm
```

## Installation

### HACS (Recommended)

This integration is available in the HACS default repository.

1. Open HACS in Home Assistant
2. Search for "Ecopower Dynamic Prices"
3. Click "Download"
4. Restart Home Assistant

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=eliaslecomte&repository=ecopower-dynamic-prices&category=integration)

### Manual Installation

1. Copy the `custom_components/ecopower_dynamic_prices` folder to your Home Assistant `custom_components` directory
2. Restart Home Assistant

## Configuration

1. Go to **Settings** > **Devices & Services**
2. Click **Add Integration**
3. Search for "Ecopower Dynamic Prices"
4. Select your source sensor (from EPEX Spot or Energi Data Service)
5. Configure cost parameters (defaults are provided for Ecopower Belgium)

The integration will create a device named based on your source sensor, e.g., "Ecopower (Epex Spot)" or "Ecopower (Energi Data Service Total Price)".

## Supported Source Integrations

- [EPEX Spot](https://github.com/mampfes/ha_epex_spot)
- [Energi Data Service](https://github.com/MTrab/energidataservice)

## Entities Created

Entity IDs are automatically generated based on the source sensor name. For example, if your source sensor is `sensor.epex_spot_be_price`, entities will be named like `sensor.ecopower_epex_spot_be_price_consumption_price`.

### Sensors

| Entity | Description |
| ------ | ----------- |
| `sensor.<name>_consumption_price` | Current consumption price with all costs |
| `sensor.<name>_injection_price` | Current injection price with deductions |

### Number Entities (Editable)

All cost parameters can be adjusted at runtime via number entities.

**Ecopower-specific:**

| Entity | Default | Description |
| ------ | ------- | ----------- |
| `number.<name>_consumption_multiplier` | 1.02 | Ecopower margin on market price |
| `number.<name>_ecopower_tariff` | 0.01892 €/kWh | Includes GSC and WKK |
| `number.<name>_injection_multiplier` | 0.98 | Ecopower margin on injection |
| `number.<name>_injection_deduction` | 0.014 €/kWh | Ecopower injection fee |

**Belgian Energy Costs:**

| Entity | Default | Description |
| ------ | ------- | ----------- |
| `number.<name>_gsc_groene_stroom` | 0 €/kWh | Green electricity certificates |
| `number.<name>_wkk` | 0 €/kWh | CHP certificates |
| `number.<name>_afname_tarief` | 0.0589 €/kWh | Distribution network tariff |
| `number.<name>_bijdrage_energie` | 0.0019 €/kWh | Energy contribution fee |
| `number.<name>_bijzondere_accijns` | 0.0475 €/kWh | Special excise tax |
| `number.<name>_btw_vat_rate` | 6 % | VAT percentage |

## Price Formulas

From [1 January 2027](https://ecopower.be/nieuws/lichte-aanpassing-prijsformules-nauwelijks-impact-op-de-prijs), Ecopower includes GSC and WKK in its Dynamische Burgerstroom rate.
With market prices in €/kWh, consumption starts at `1.02 × market_price + 0.01892` before grid charges, taxes and VAT. Injection pays `0.98 × market_price − 0.014`.

On upgrade, the integration updates the old supplier and certificate rates together if all three match the previous tariff. If you customized any of them, check all three to avoid counting certificates twice. The injection deduction updates independently if it was €0.015/kWh.

### Consumption Price

```text
((market_price * consumption_multiplier) + all_costs) * (1 + vat_rate / 100)
```

Where `all_costs` = supplier_cost + green_certificates + chp_certificates + distribution_cost + energy_contribution + excise_tax

### Injection Price

```text
(market_price * injection_multiplier) - injection_deduction
```

## Sensor Attributes

Both sensors include rich attributes for charting:

```yaml
# Detailed format (like EPEX Spot)
data:
  - start_time: '2025-12-25T00:00:00+01:00'
    end_time: '2025-12-25T01:00:00+01:00'
    price_per_kwh: 0.1892

# Simplified format (like Energi Data Service)
raw_today:
  - hour: '2025-12-25T00:00:00+01:00'
    price: 0.1892
today: [0.1892, 0.1856, ...]
tomorrow: [0.2134, ...]

# Statistics
today_min: 0.1523
today_max: 0.2456
today_mean: 0.1834
tomorrow_min: 0.1456
tomorrow_max: 0.2234
tomorrow_mean: 0.1756
tomorrow_valid: true
source_entity: sensor.epex_spot_be_price
```

## Example ApexCharts Card

```yaml
type: custom:apexcharts-card
header:
  show: true
  title: Electricity Prices
graph_span: 48h
span:
  start: day
series:
  - entity: sensor.ecopower_epex_spot_consumption_price
    name: Consumption
    data_generator: |
      return entity.attributes.data.map((entry) => {
        return [new Date(entry.start_time).getTime(), entry.price_per_kwh];
      });
  - entity: sensor.ecopower_epex_spot_injection_price
    name: Injection
    data_generator: |
      return entity.attributes.data.map((entry) => {
        return [new Date(entry.start_time).getTime(), entry.price_per_kwh];
      });
```

## License

MIT License - see LICENSE file for details.

## Contributing

Contributions are welcome! Please open an issue or pull request on GitHub.
