`type: markdown
title: Trains XX ⇄ XX
content: |-
  ### 🚄 Départs XX → XX
  {% for train in [
    'sensor.sncf_train_1_XX',
    'sensor.sncf_train_2_XX',
    'sensor.sncf_train_3_XX'
  ] %}
    {% set t = state_attr(train, 'departure_time') %}
    {% set b = state_attr(train, 'base_departure_time') %}
    {% set r = state_attr(train, 'delay_minutes') %}
    {% set name = state_attr(train, 'direction') %}
    {% set h = t.split(' - ')[1] if t else '??:??' %}
    {% set hb = b.split(' - ')[1] if b else '??:??' %}
    {% set s = "<s>" ~ hb ~ "</s> " ~ h if r > 0 else h %}
    {% set st = "🚨 Retard: " ~ r ~ " min" if r > 0 else "✅ À l'heure" %}
    **{{ s }} - {{ name }} - {{ st }}**
  {% endfor %}
  ### 🚄 Départs WW → WW
  {% for train in [
    'sensor.sncf_train_1_XX',
    'sensor.sncf_train_2_XX',
    'sensor.sncf_train_3_XX'
  ] %}
    {% set t = state_attr(train, 'departure_time') %}
    {% set b = state_attr(train, 'base_departure_time') %}
    {% set r = state_attr(train, 'delay_minutes') %}
    {% set name = state_attr(train, 'direction') %}
    {% set h = t.split(' - ')[1] if t else '??:??' %}
    {% set hb = b.split(' - ')[1] if b else '??:??' %}
    {% set s = "<s>" ~ hb ~ "</s> " ~ h if r > 0 else h %}
    {% set st = "🚨 Retard: " ~ r ~ " min" if r > 0 else "✅ À l'heure" %}
    **{{ s }} - {{ name }} - {{ st }}**
  {% endfor %}
`