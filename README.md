<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Ahmad Hamid Ahmad</title>
  <style>
    :root {
      --teal-dark: #1d5c63;
      --teal-btn: #256870;
      --teal-light: #e6f0f1;
      --bg-gray: #eef1f2;
      --card-bg: #ffffff;
      --text-main: #222526;
      --text-muted: #5a6366;
      --border-color: #dce2e4;
      --moon-yellow: #ebd154;
      --moon-dark: #636363;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans Arabic", Tahoma, Arial, sans-serif;
      background-color: var(--bg-gray);
      color: var(--text-main);
      line-height: 1.5;
      padding-bottom: 36px;
    }

    /* Header Section */
    .header {
      background-color: var(--teal-dark);
      color: #ffffff;
      padding: 16px 18px 18px;
      position: sticky;
      top: 0;
      z-index: 50;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.14);
    }

    .header-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .header-left-icons {
      display: flex;
      align-items: center;
      gap: 14px;
      padding-top: 8px;
    }

    .icon-btn {
      background: none;
      border: none;
      color: #ffffff;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 6px;
      border-radius: 50%;
      transition: background 0.2s;
    }

    .icon-btn:active {
      background: rgba(255, 255, 255, 0.18);
    }

    .gps-dot {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background-color: #ffffff;
      display: inline-block;
      box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.25);
    }

    .gps-dot.searching {
      background-color: #ffd166;
      animation: pulse 1.2s infinite;
    }

    .gps-dot.active {
      background-color: #6ee7b7;
      box-shadow: 0 0 0 4px rgba(110, 231, 183, 0.3);
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.3); opacity: 0.6; }
    }

    .header-info {
      text-align: center;
      flex: 1;
    }

    .city-title {
      font-size: 1.55rem;
      font-weight: 700;
      letter-spacing: -0.3px;
      margin-bottom: 2px;
    }

    .gmt-date {
      font-size: 0.92rem;
      opacity: 0.95;
      direction: ltr;
      display: inline-block;
      font-weight: 500;
    }

    .sub-date {
      font-size: 0.85rem;
      opacity: 0.93;
      margin-top: 2px;
    }

    .credit-line {
      font-size: 0.78rem;
      opacity: 0.85;
      margin-top: 4px;
    }

    .header-notice {
      margin-top: 10px;
      font-size: 0.82rem;
      line-height: 1.45;
      color: #eaf4f5;
      text-align: right;
    }

    .header-bottom {
      margin-top: 12px;
      padding-top: 8px;
      border-top: 1px solid rgba(255, 255, 255, 0.14);
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.95rem;
    }

    .live-clock {
      direction: ltr;
      font-variant-numeric: tabular-nums;
      font-weight: 600;
      font-size: 1rem;
    }

    .status-text {
      font-weight: 500;
      font-size: 0.9rem;
    }

    /* Main Container */
    .container {
      max-width: 520px;
      margin: 0 auto;
      padding: 14px 14px 20px;
    }

    /* Controls Bar */
    .controls-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 12px;
    }

    .date-label {
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      white-space: nowrap;
    }

    .date-input-wrap {
      flex: 1;
      position: relative;
      background: #ffffff;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      height: 42px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 0 12px;
    }

    .date-input-wrap input[type="date"] {
      border: none;
      background: transparent;
      font-size: 0.96rem;
      font-family: inherit;
      color: var(--text-main);
      width: 100%;
      text-align: center;
      direction: ltr;
      outline: none;
    }

    .btn-primary {
      background-color: var(--teal-btn);
      color: #ffffff;
      border: none;
      border-radius: 10px;
      padding: 0 16px;
      height: 42px;
      font-size: 0.95rem;
      font-weight: 600;
      font-family: inherit;
      cursor: pointer;
      white-space: nowrap;
      transition: opacity 0.2s, transform 0.1s;
    }

    .btn-primary:active {
      opacity: 0.85;
      transform: scale(0.98);
    }

    /* Location Row */
    .location-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 4px 12px;
      border-bottom: 1px solid var(--border-color);
      margin-bottom: 12px;
    }

    .loc-details {
      text-align: right;
    }

    .loc-title {
      font-size: 1rem;
      font-weight: 600;
      color: var(--text-main);
    }

    .loc-coords {
      font-size: 0.88rem;
      color: var(--text-muted);
      direction: ltr;
      display: inline-block;
      margin-top: 2px;
      font-variant-numeric: tabular-nums;
    }

    .gps-trigger-btn {
      background: #ffffff;
      border: 1px solid var(--border-color);
      width: 40px;
      height: 40px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      color: var(--teal-dark);
    }

    .gps-trigger-btn:active {
      background: var(--teal-light);
    }

    /* Search Row */
    .search-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 16px;
    }

    .search-input {
      flex: 1;
      height: 44px;
      border-radius: 12px;
      border: 1px solid var(--border-color);
      background: #ffffff;
      padding: 0 14px;
      font-size: 0.95rem;
      font-family: inherit;
      color: var(--text-main);
      outline: none;
    }

    .search-input:focus {
      border-color: var(--teal-dark);
    }

    /* Cards */
    .card {
      background: var(--card-bg);
      border-radius: 18px;
      padding: 18px 20px;
      margin-bottom: 14px;
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.05);
      border: 1px solid rgba(0, 0, 0, 0.04);
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .card-title {
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--text-main);
    }

    .card-icon {
      width: 34px;
      height: 34px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .data-row {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      padding: 8px 0;
      gap: 12px;
    }

    .data-label {
      font-size: 0.98rem;
      color: var(--text-main);
      font-weight: 500;
      text-align: right;
      flex: 1;
    }

    .data-value {
      font-size: 0.98rem;
      color: var(--text-main);
      font-weight: 600;
      direction: ltr;
      text-align: left;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .data-value.rtl-val {
      direction: rtl;
      text-align: left;
      white-space: normal;
    }

    .card-note {
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px solid #f0f2f3;
      font-size: 0.84rem;
      color: var(--text-muted);
      line-height: 1.55;
      text-align: right;
    }

    /* Expandable Sun Extra Rows */
    .sun-extra {
      display: none;
      border-top: 1px dashed var(--border-color);
      margin-top: 6px;
      padding-top: 6px;
    }

    .sun-extra.open {
      display: block;
    }

    .expand-btn {
      width: 100%;
      background: none;
      border: none;
      padding: 6px 0 0;
      margin-top: 4px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      color: var(--text-muted);
    }

    .expand-btn svg {
      transition: transform 0.25s ease;
    }

    .expand-btn.rotated svg {
      transform: rotate(180deg);
    }

    /* Moon Phases Grid */
    .phases-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px 12px;
      margin-top: 6px;
    }

    .phase-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: #fafbfc;
      padding: 8px 10px;
      border-radius: 12px;
      border: 1px solid #f0f2f3;
    }

    .phase-text {
      text-align: right;
    }

    .phase-name {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-main);
      line-height: 1.3;
    }

    .phase-date {
      font-size: 0.82rem;
      color: var(--text-muted);
      direction: ltr;
      display: inline-block;
      margin-top: 2px;
    }

    /* Footer */
    .footer-card {
      text-align: center;
      font-size: 1.35rem;
      font-weight: 700;
      padding: 18px;
    }

    .footer-caption {
      text-align: center;
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-top: 6px;
      padding: 0 12px;
    }

    /* Drawer / Saved Cities Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      z-index: 100;
      display: none;
      align-items: flex-end;
      justify-content: center;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-sheet {
      background: #ffffff;
      width: 100%;
      max-width: 520px;
      border-radius: 20px 20px 0 0;
      padding: 18px;
      max-height: 80vh;
      overflow-y: auto;
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-color);
    }

    .city-list {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .city-chip {
      background: var(--bg-gray);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 10px 12px;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text-main);
      cursor: pointer;
      text-align: right;
    }

    .city-chip:active {
      background: var(--teal-light);
      border-color: var(--teal-dark);
    }
  </style>
  <link rel="icon" type="image/png" sizes="512x512" href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAgAAAAIACAYAAAD0eNT6AAAfuklEQVR42u3dT4yV5b3A8bPUBWF6L3BvucWwM4Rw0aHttE6n9B9toYj/GBH/MLZXEocYSUjcTCRsXBKJboyJxoUS44YFMXGDJiYmBjOxibgxUVYksxuTRhYa8b2/Rx8q4DDODOec93nf9/Mmn2T6Rzw85zy/37cD0l7P07dnw8P/NxI2hq1hIuwKk2EqPB4Oh6fCTDgajoUKoKOO5Vk4k2fj4Twrp/Ls3JVn6dY8W0dsGk/di351uDVsD3vDdHg6PBteCafCmXA2fBzOh7kwH74IX4avwzcGANBh3+RZ+GWejfN5Vp7Ps/NsnqWn8mx9Ns/a6Tx7t+dZvNpm8gxq4W8I42FfOBKOh5P5g/lR/sB+5TIDDNxXeeZ+lGfwyTyTj+QZnWb1BpvLs9KFvyaMhf35W1MvhrfCufC5CwhQnM/zjH4rz+yZPMPTLF9js3kWW/q3hB3hUDgRTudvQV10sQAa52Ke4afzTD+UZ/wtNp4nLf31+QPxZHghvBMuuDgArXMhz/gX8sxPs3+9Tdippf+Pm8NYOBieC2+HuVAB0AlzefY/l3dB2gk325BtXfwP/WND2BOOhVPh01AB0Gmf5p1wLO8Iv4GwRYt/c5gKz4f3wkUfeACucTHviOfzzthsgzZ38Y+G6fBKOOfDDcASncu7I+2QURu1OYt/W3ginPRtfgBu8JcHTuadss2GLXfxb8m19lo474MLQJ+cz7sl7ZgtNm45i39j/vWal8MnPqgADMgnedeknbPRBq5v8a/Kv2PzRPjQBxOAIfkw7560g1bZyMNd/mNhJpwJl3wYARiyS3kHpV00ZjMPfvGvz996eTXM+QACULO5vJPSbvInCw5o+U+EZ8IHPnAAFOaDvKMmbOz+Lf614UB4Pcz7kAFQqPm8q9LOWmuD39Dy//toOBreDxUANMD7eXf5Q4RW8vzswb/vDi+GC6ECgAa5kHfYbht96Yt/XXgsnPYBAqDhTuedts6GX3z5bwoz4awPDQAtcTbvtk02/cLLfzwcD5/5sADQMp/lHTdu41+9/HeGl8K8DwkALTWfd91Om/+75T8Z3giXfDgAaLlLeedNdnnx3xQOhDd9IADomDfzDrypa8t/VTgYzvgQANBRZ/IuXNWV5T8SpsO73nwAOu7dvBNHurD8D4X3vOkA8K338m4cafO3/actfwBYMAKmW/fLAT978NGbwsHwbqgAgB94N+/K9vzGwJ/tf/RAOBMqAOC60q480JblPxne9KYCwJKknTnZ9OW/M7zhzQSAZUm7c2dTl/94eClc8kYCwLJcyjt0vGnLf1M4Hua9iQCwIvN5l25qyvJfF2bCZ948ALghn+Wduq4JAfBYOOtNA4C+SDv1sdKX/+5w2psFAH2VduvuUpf/aHjRmwQAA5F27Ghpy39tOBoueIMAYCAu5F27trQ/6e99bw4ADFTatQcKWf5TE+H1UAEAA5d27kS9y/+BqfXhmTAfKgBg4Obz7l1fZwBMhQ+8GQAwVGn3TtW1/MfCq94EAKhF2sFjw17+q8JMmPMGAEAt5vIuXjXMANgTzjh8AKhV2sV7hrX8N4YT4ZKDB4BaXco7eeOwfuPfhw4dAIrw4cB/Q2D8DbaElx02ABQl7eYtgwyA6fCJgwaAoqTdPD2o5b8tvOaQAaBIaUdvG0QAPBHOO2AAKFLa0U/0efkfGA0nQwUAFCvt6v79Xwb/z74D0+HTUAEAxUq7erpfy39zeMWhAkAjpJ29uR8BMBXOOVAAaIS0s6dudPlvCM87TABolLS7N9xIAOwJ7zlIAGiUtLv3rHT53xyOhYsOEgAa5WLe4TevJADGwimHCACNlHb42EoC4KB/9A9YPfor5wDN/UcCDy53+a8Pzzk86NaiXy7nBsVLu3z9cgJgR3jbwUG7VRdnV7T4hQA0RtrlO5YTAE+GOQcH7Vn01+rH4hcCULy0y59c4vJ/5JbwQqiA5lpo6Q9y+X8fAc4eCpN2+i0/HgD3P7IjvBMqoHkWW/yDXv7/jgDvA5Qk7fQdSwmAQ+GCAwPLXwRAK6SdfujHlv+acMJhgeUvAqBV0m5fs1gAjIXTDgras/jrWv4iAIqSdvvYYgGwP3zsoMDyFwHQKmm3718sAGbCRQcFAkAAQKuk3T5zveW/IbzokMDyFwHQSmnHb1goAMbDWw4I2rH8BQBwjbTjxxcKgH3hnAMCy18EQCulHb9voQA4Ej53QCAABAC0UtrxR65d/qvDcYcD7Vj+AgC4jrTrV18RAA/fGk6GCihX8wPAewg1S7v+1isDYHs442BAAAgAaLW067d/HwCTD+8NH4UKKNNyln+xAeB9hLqlXb/3ygCYDnMOBtoRACUufxEARUi7fvrKAHg6fOVgwHcALH9otbTrn768/EfCsw4FBIAAgE5IO38kBcDG8IoDAQEgAKAT0s7fmAJgazjlQEAACADohLTzt6YAmAhnHAi0Z/kLAGARaedPpADYFc46EPAdAAEAnZB2/q4UAJPhYwcCvgtg+UMnpJ0/mQJgKpx3ICAABAB0Qtr5UxEADz0e5kIFlGslAVBKBHj/oChp5z+eAuBwmHcgIAAEAHRC2vmHe+v3PvRU+CJUQLlWGgB1R4D3DoqTdv5TKQBmwpcOBESA5Q+dkHb+TAqAo+FrBwLtDoBhR4D3C4qVdv7RFADHwjcOBNofAMOKAO8VFC3t/GM9BwEiwPKH7hEA0MEAGFQEeH9AAAANiIB+hUD6cbwvIACAhkXASkPg8l/r/QABADQ4Aq4XBov9594HEABACwPgx3gfoLEB8GAFNFe9y9/5Q1MJABACFj90MgDuiy+AVhjK8nfO0AoCAESA5Q8CABACFj8IAKCzMeDcQAAALQ4D5wACAAAQAACAAAAABAAA0OgA2F8BAN0iAABAAAAA3QiAe+MLAKBTBAAACADa4Ns/3c05AOYKAqA7F/QHf567cwHMFQRAty6pywqYKwgAFxXAXEEAdOWSuqwsZvRRZ4C5IgBQ6jR2idfF+ZsrCABcVFq65MWBuWKutDYAHqhoh4UvqXNpmtFH28v7a65QDgHQIv/650PfShf08tfOxcIXBJgrCICOXNQrORcLXxBgrrBgAPz0ngcq2mGhi+pcynD7FMvlc2OuMFgCwEXF0hcDmCsCABeVLi399Ou6YgBzRQDgotKR/6W/0O/s9p0BzBUBgItKi7/Fv9g/2+2XCDBXBAAuKi39tf02BoAQMFcQAC6qi2rpr3D5tyUCxIC5ggBwUV1Ui79j3wEQAuYKAsBFdVEtfgEgBMwVFg+AfRXtsPBFdS7LcftUNyy8/Lvxc/c5N1f4jgBwUenY8r82BLr48/Z5N1cQAC4qnVyACAFzhd5P744vaIUFL6pzua7bD8B33AdzpYsEgItq8YMQMFcEAC6q5Y8IwFwRALioFn+rpc+IcxAC5ooAwEW1/Duy9K/H+YgAc0UA4KJa/B1b/iJACJgrAgAX1fLv6PIXASLAXBEANPRiXo/lb/kvl3PrZgSYKwKAllzQLl1YC0oACAFzhWUFwP0VzXAjF/SHF7ZdZ2MpCYDhR4C50va50nYCoIOXtG2X1TLq//IXAd2IAHNFADiIDl7SNlxWC8h3AISAuYIAsPw7dlktHQEgAswVbjQA7oovKNZQLmrDzuT2R/axTCsKAOe2bOZKc+dKFwmAjl/Spl1WS2Y4EeC82hsB5goCwCVt3GW1XIYTAc6pvRFgriAABEDjLqqlMpwIcD7tjgBzBQFg+TfqslomAkAEmCsIAAHQsYtqiQgAEWCuIAAs/w5dVotDAAgBcwUBIAA6dlEtCwEgAswVhhIAkxXlKOOi1nsGtz9yPwO0eAA4n0EyVyiJALD8i7qsloQAEAHmCgJAAHTsoloOAkAEmCsIAAHQsYtqKQgAEWCuMOQA+O89kxVlKOmiDvPnfdvD9zNEi73vzme4zBXqJAAEQK0X1RIQACLAXEEACICOXVTDXwAw+AgQAAgAAVDURTX0BQDDiQABgAAQAMVcVMNeADC8CBAACABLv5jLa9ALAAYbAF2cKwgAAVD4RTXkBQCDjwABgAAQAEVdVMNdADCcCBAALDEA9lbUp1kXdeU/z9senqQQiweA8ymFucKgCQABIAAEgAAQAAJAACAA+n9RDXMBwHAjQAAgAARA7RfVEBcADD8CBABLC4A74wtq06iLusyf220PTVKgRQPA+RTJXGEQBIAAEAACQAAIAAEgABAA/bmohrYAoL4IEAAIAAFQy0U1rAUA9UaAAEAANFh1cbY2N/raDWoBQBm/FNCmuYIAEACFX1RDWgBQbgQIAASAABjIRTWcy1vog+LcmxkBAgABIAAEgGUvCgSAABAA91WUp96LuvzXe9tDexmAJv1mrh8GgfdvkLowVxgsASAABIClLwYEgAAQAAiAWcvf0hcDLY0AAYAAEAACwNIXAwJAAHQ+AHbHFxSn1ou6jNd524N7WSaLf4EQ8LlYsTbOFYZDAAiAFV9Uw9fSFwPNigABgAAQAALA4hcCAkAACACHIACWf1ENXYtfCDQvAgQAAkAACACLXwgIAAEgAByCAFjeRTVsLX8R0MwIEAAIAAEgACx+ISAABIAAcAgCYOkX1ZC1+IVAcyNAAHBNANxbUZ56L+r1X9dtD95HsHxLigCfxys1ca5QDwEgAASA5S8CBIAAEAAIgFnL3+IXAi2NAAGAABAAAsDyFwECQAB0PQD+62/3VpSnzou60OvZuv++zrJUm6fLn9fLmjBXqJcAEAACwOIXAgJAAAgABMCs5W/5i4CWRoAAQAAIAAFg+YsAASAABIBDEAACwPIXAQJAAAgABIDljwhoZQQIAASAABAAlr8IEAACQADcU1Geei/q969j6/57W89S7GIE3NsZJc4VyiAABMB1L6rljwhoVwQIAASAABAAlj8digABgAAQAALA8qeDESAAEAACYMkX1fJHBLQvAgQAVwfArviC4tR6UXfdY/kjAtoWAAXMFcoiAASAAAABIAAEAAJg1vJHBLSUAEAACIDOBYDlhggQAAgAAdCxALDUEAECAAEgAAQACAABgAAQAG0PAMsMESAAuG4A3F1RnnoD4J5WsMS48Qi4p1XqDQBzvTQCQAC0MgAsL0SAAEAACAABAAJAACAABEDbA8DSQgQIAASAABAAIAAEAAJAALQ9ACwrRIAAYKkBsDO+oDi1BsAD9zSSJcXAI6Chd+OyWgPAXC+OABAAAgAEgAAQAAiAWcsfWhoBAgABIAAEAAgAASAAHIIAaHYAWEqIAAGAABAAAgAEgABgaQFwV0V56g2AuxvDMqK+CLi7ceoNAHO9NAJAAAgAEAACQAAgAAQACAABIAAQAJY/tCYCBAACQAAIABAAAkAAOAQB0LwAsHwQAQKAGwyAdX+9q6I8dV7U/913d/EsHkrRhPtyWZ1zxVwvjwAQAAIABIAAEADUxYCz/BEBXbor5r4AQAAIAASAAEAACADDTQAgAAQAAkAAGG6WPyJAADCoANhTUb+yB9tdxbBocE/acV/M/foJAAEgAEAACAABgAAod7BZMogAAYAAEAACANwVAYAAaJ96/yCgu3w7E1ryywBXqvcPAjLXBQACQAAgAAQABQTAX+ILilNrANx/V3EsFxoTAQXen8tqDQBzvTgCQAAIABAAAkAAIAAEAAgAASAAEAACAASAABAACAABAAJAAAgABIDlDw2KAAHANQFwZ0V5uhwA1w5RC4UmB0BJUVBvAJjrpREAAmDoAWBBQD3fMRAACAABMPQAMOSh/hgQAAgAATC0ADDQoZwQEAAIAAEw8AAwwKG8EBAACAABMLAAMLCh3BAQAFwdAH+OLyhOrQEwedeKGNIw4AhY4d28rNYAMNeLIwAEQF8CwHCG8iNAACAABEBfA8BQhmZEgABAAAiAvgWAYQzNiQABgAAQAH0JAEMYmhUBAgABIABuOAAMX2heBAgArgmA3RXlqTcA9izK0IXSImDPktQbAOZ6aQSAAFhWABi20NwIEAAIAAEgAEAACAAB4BAEwNICoI1Ds85zpl5djAABgAAQAAJAAAgAASAABIBDEAA/HgBt/tapZWj5dyUCBABXBcDaHbsrylPnRd2yd88PCAAEQDMsdH8vq/PMzfXyCAAB8KMB0IXfQGUpWv5diAABgAAQAAJAAAgAASAABIBDEADXD4Au/WNUlqPl3/YIEAAIAAEgAASAABAAAkAAOAQBIAAEgAAQAAKggwHwt4ry1BsAd36ri3+amiVp+bcrAu68Sr0BYK6XRgAIAAEgAASAABAAAgABIAAQAAJAAAgABIAAQAAIAAEgABAAAgABIAAEgABAAAgABIAAEACNDYA/xRcUp9aLGn//LfcJAARA4wMg7vFlJcwVyiIABIAAEAACQAAIAAGAAOh2AIgAAdDWCBAACAABsOSLeuX/ergeiwXqtZR7WtJcQQAgAAABgABAAAACgCEHwK6K8tR7Ub9/HVvu270oAxjqDoDF72iJc4UyCAABIABAAAgAAYAAEAAgAASAAKDzAfBjEWAAQ7kBUPJcQQAgAAABgABAAAACAAEgAIq5qAIAmhUATZgr1B0Af4wvKE6tF3WB17Pl3t0LMoCh5gC4zt1swlyhXgJAACz5ogoAaEYANGmuIAAQAIAAQABQ6kUVAFB2ADRxriAAEACAAGB4AbCzojz1XtTrv64t9/7tKgYw1B0AV9/JJs4V6iEABMCyL6oAgDIDoMlzBQGAAAAEAAJAAJR6UQUAlBUAbZgrCAAEACAAEAACoNSLKgCgjABo01xBAAgAAQAIAAYZAGv+sLOiPHVe1Ka8TmC2lXOF4RAAAkAAgAAQAAIAASAAQAAIAAGAABAAIAAEQFsD4K8V5an3ojbjdQKzrZwrDIcAEAACAASAABAACAABAAJAAAgABIAAAAEgAAQAAkAAgAAQAAIAAWAAgwAQAAIAAQC4rwJAACAAAPdVABQcAL+PLyhOrRe1Ia8TmG3lXGE4BIAAaNRAGfn5HbWzdMrVxc+HAEAACAABIAAEgAAQAAgAASAABIAAEAACgEUD4C8V5an3opb7OgUAPh/Nua8rfZ0MhwAQAAJAAAgAASAABAACQAAIAAEgAASAAEAACAABIAAEgAAQAAgAASAABIAAEAACAAFgwCMABIAAEAAIAAMeAeC+CgABgAAw4PH5EAACoOAA+F18QXFqvagFv04BgM9Hc+7rSl8nwyEABEBjBkoJw10AWP4CQAAIAASAAEAACAABIAAQAAY8AkAACIBGBcCfK8pT70Ut83UKAHw+mnNfb+R1MhwCQAAIAAEgAASAABAACAABIAAEgAAQAAIAASAABIAAEAACQAAgAEp6nYAAQAAIAAEAAkAAIAAEgAAAASAAEAACQACAABAAXB0A/7n9zxXlqfOiNuV1ArOtnCsMhwAQAALA71z3T1UIAAEgABAAAkAACAABIAAEAAJAAAgAASAABEBbA2BHRXnqvajNeJ0CQAAw28q5wnAIAAEgAASAABAAAkAAIAAEgAAQAAJAAAgABIAAEAACQAAIAAGAABAAAkAACAABIAAQAAawABAAAkAACAAEAAJAALivAkAAIAAQAALAfRUABQfAb+MLilPrRW3I6xQAAoDZVs4VhkMACAABIAAEgAAQAAIAASAABIAAEAACQAAgAASAABAAAkAAtDUA/lRRnnovajNepwAQAMy2cq4wHAJAAAgAASAABIAAEAAIAAEgAASAABAAAgABIAAEgAAQAAJAACAABIAAEAACQAAIAASAASwABIAAEAACAAGAABAA7qsAEAAIAASAAHBfBYAAQAAgAASAAKCkAJiILyhOrRe1Ia9TAAgAZls5VxgOASAABIAAEAACQAAIAASAABAAAkAACICOBMAfK8pT70VtxusUAAKA2VbOFYZDAAgAAWD5CwABIAAEAAJAAAgAASAABIAAQAAIAAEgAASAABAACAABIAAEgAAQAAIAAWAACwABIAAEgABAACAABID7KgAEAAIAASAA3FcBIAAQAAgAASAAKCgA/uM3f6woT50X9V//fGjJDGABIABm3dclMNfLIwAKt5zLDVAac1wAIAAAAUBZAfCHinIZIECzA8AcL5UAEAAAAkAAIAAABIAAQAAACAABgAAAEAACAAEAIAAEAAIAQAAIAAQAIADMcQGAAAAEACUFwHh8Qd/V8ed8A5Smb/9fAvZK3wmAwgMAAAEgAAQAgACgXwHw+4r+c2EB+hkA9kq/CQABACAABAACAEAACAAEAIAAEAAIAAABIAAQAAACQAAgAAAEgAAQAAAIAAEgAAAQACUFwB3xBX3nwgL0MQDslb4TAAIAQAB0MwB+V9F/LixAPwPAXuk3ASAAAASAAEAAAAgAAYAAABAAAgABACAABAACAEAANDgAjoVvHIYAABAAnZB2/rEUAEfD1w4EADoh7fyjKQBmwpcOBAA6Ie38mRQAT4UvHAgAdELa+U/1fvLr3x0O86ECAFov7fzDKQAeD3MOBAA6Ie38xyMAtk+F86ECAFov7fypFACT4WMHAgCdkHb+ZAqAXeGsAwGATkg7f1cKgIlwxoEAQCeknT+RAmBrOOVAAKAT0s7fmgJgY3jFgQBAJ6SdvzEFwEh41oEAQCeknT/SS0988XT4yqEAQKulXf907/IT/2I6zDkYAGi1tOunrwyAveEjBwMArZZ2/d7vA+BX27eHM6ECAFor7frtVwbAreGkgwGAVku7/tYrAuC3q8PxUAEArZV2/erelU/8G0fC5w4HAFop7fgjvWuf+Df3hXMOCABaKe34fQsFwHh4ywEBQCulHT++UABsCC86IABopbTjN/QWeuI/mAkXHRIAtEra7TO96z3xH+4PHzsoAGiVtNv3LxYAY+G0gwKAVkm7fWyxAFgTTjgoAGiVtNvX9BZ74r9wKFxwWADQCmmnH+r92BP/pR3hHQcGAK2QdvqOHw+Asd/eEl4IFQDQeGmn39JbyvOTsYknw1yoAIDGSrv8yd5Sn/gv7whvOzgAaLS0y3csJwDWh+ccHAA0Wtrl63vLeeIvOBg+dXgA0Ehphx/sLfeJv2gsnHKAANBIaYePrSQAbg7HwkWHCACNcjHv8Jt7K3niL9wT3nOQANAoaXfv6a30ib94Q3jeQQJAo6TdvaF3I0/8AFPhnMMEgEZIO3uqd6NP/CCbwysOFAAaIe3szb1+PPEDTftHAgGgEf/o33SvX8/ILydGw8lQAQDFSrt6tNfPZ+SXv3kinA8VAFCctKOf6PX7iR90W3jNAQNAkdKO3tYbxBM/8HT4xCEDQFHSbp7uDeqJH3xLeNlBA0BR0m7e0hvkE3+DqfChwwaAIqSdPNUb9BN/k43hRLjk0AGgVpfyTt7YG8YTf6M94YyDB4BapV28pzesJ/5mq8JMmHP4AFCLubyLV/WG+cTfcCy86g0AgFqkHTzWq+PJvyHwA28CAAzVB0P5jX+LBMD68EyY92YAwFDM5927vlfnM/KL30yE10MFAAxc2rkTvRKekV+MHwjvhwoAGJi0aw/0SnnixawNR8MFbw4ADMSFvGvX9kp64gWNhhe9QQAwEGnHjvZKfOKF7Q6nvUkA0Fdpt+7ulfzEC3wsnPVmAUBfpJ36WK/0J17kujATPvOmAcAN+Szv1HW9JjzxQjeF42HemwcAKzKfd+mmXpOeeMHj4aVwyZsIAMtyKe/Q8V4Tn3jhO8Mb3kgAWJa0O3f2mvzET2AyvOnNBIAlSTtzsteGZ+S7PynwjDcVABaVduWBXluekZ+P3xQOhndDBQD8wLt5V97Ua9Mz8vM7VoXp8F6oAIB/ey/vyFW9Nj7xExsJh0QAAFy1/NNuHOm1+ckRkCrnXW86AB33bt6J7V7+1/xywMFwxpsPQEedybtwVa9LT/yEbwoHwps+BAB0zJt5B97U6+oTP/nJ8Ea45AMBQMtdyjtvsuf5NgJ2hpfCvA8HAC01n3fdTpv/6ggYD8fDZz4kALTMZ3nHjdv4C0fApjATzvqwANASZ/Nu22TTLx4B68Jj4bQPDQANdzrvtHU2/NJDYHd4MVzwAQKgYS7kHbbbRl/Bs3rbHaPhaHg/VADQAO/n3TVqk99QBPx6bTgQXg/zoQKAAs3nXZV21lobvH8hMBGeCR/4kAFQmA/yjpqwsQcTAevDVHg1zPnAAVCzubyT0m5ab1MPPgTGwkw4Ey75AAIwZJfyDkq7aMxmHm4ErAp7wonwoQ8jAEPyYd49aQetspHrC4GN+VsvL4dPfDABGJBP8q5JO2ejDVxOCGwJ0+G1cN4HFYA+OZ93S9oxW2zcckNgW3ginAyf+uACsEKf5l2Sdso2G7Y5ITCaa+2VcM4HGYAlOpd3R9oh/jCfBofA5vzrNc+H98JFH24ArnEx74jn887YbIO2JwQ25N+xeSyc8ssDAORdcCrvhrQjNtiYbQ2B0V/fHMbCwfBceDvMhQqATpjLs/+5vAvSTrjZhuxUDPxqfdgRngwvhHfChVAB0CoX8ox/Ic/8NPv9yX2eb2PglvyBOBROhNPh43DRxQFonIt5hp/OM/1QnvG32HiexWJgTRgL+8NMeDG8Fc6Fz10sgOJ8nmf0W3lmz+QZnmb5GpvNs9Ig2BDGw75wJBwPJ8OZ8FGYC1+5gAAD91WeuR/lGXwyz+QjeUanWe038nkGFgSrw61he9gbpsPT4dnwSjiVP5hn87egzucP7Hz4InwZvg7fuMxAh32TZ+GXeTbO51l5Ps/Os3mWnsqz9dk8a6fz7N2eZ/Fqm8lTdxiMhI1ha5gIu8JkmAqPh8PhqfytqaPhmAEAdNixPAtn8mw8nGflVJ6du/Is3Zpn64hN07/n/wEQR/llCmykGQAAAABJRU5ErkJggg==" />
  <link rel="apple-touch-icon" sizes="512x512" href="data:image/png;base64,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AeC+CgABgAAw4PH5EAACoOAA+F18QXFqvagFv04BgM9Hc+7rSl8nwyEABEBjBkoJw10AWP4CQAAIAASAAEAACAABIAAQAAY8AkAACIBGBcCfK8pT70Ut83UKAHw+mnNfb+R1MhwCQAAIAAEgAASAABAACAABIAAEgAAQAAIAASAABIAAEAACQAAgAEp6nYAAQAAIAAEAAkAAIAAEgAAAASAAEAACQACAABAAXB0A/7n9zxXlqfOiNuV1ArOtnCsMhwAQAALA71z3T1UIAAEgABAAAkAACAABIAAEAAJAAAgAASAABEBbA2BHRXnqvajNeJ0CQAAw28q5wnAIAAEgAASAABAAAkAAIAAEgAAQAAJAAAgABIAAEAACQAAIAAGAABAAAkAACAABIAAQAAawABAAAkAACAAEAAJAALivAkAAIAAQAALAfRUABQfAb+MLilPrRW3I6xQAAoDZVs4VhkMACAABIAAEgAAQAAIAASAABIAAEAACQAAgAASAABAAAkAAtDUA/lRRnnovajNepwAQAMy2cq4wHAJAAAgAASAABIAAEAAIAAEgAASAABAAAgABIAAEgAAQAAJAACAABIAAEAACQAAIAASAASwABIAAEAACAAGAABAA7qsAEAAIAASAAHBfBYAAQAAgAASAAKCkAJiILyhOrRe1Ia9TAAgAZls5VxgOASAABIAAEAACQAAIAASAABAAAkAACICOBMAfK8pT70VtxusUAAKA2VbOFYZDAAgAAWD5CwABIAAEAAJAAAgAASAABIAAQAAIAAEgAASAABAACAABIAAEgAAQAAIAAWAACwABIAAEgABAACAABID7KgAEAAIAASAA3FcBIAAQAAgAASAAKCgA/uM3f6woT50X9V//fGjJDGABIABm3dclMNfLIwAKt5zLDVAac1wAIAAAAUBZAfCHinIZIECzA8AcL5UAEAAAAkAAIAAABIAAQAAACAABgAAAEAACAAEAIAAEAAIAQAAIAAQAIADMcQGAAAAEACUFwHh8Qd/V8ed8A5Smb/9fAvZK3wmAwgMAAAEgAAQAgACgXwHw+4r+c2EB+hkA9kq/CQABACAABAACAEAACAAEAIAAEAAIAAABIAAQAAACQAAgAAAEgAAQAAAIAAEgAAAQACUFwB3xBX3nwgL0MQDslb4TAAIAQAB0MwB+V9F/LixAPwPAXuk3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" />
  <link rel="manifest" href='data:application/manifest+json;charset=utf-8,{"name":"Ahmad Hamid Ahmad","short_name":"Ahmad Hamid Ahmad","start_url":".","display":"standalone","background_color":"#1d5c63","theme_color":"#1d5c63","icons":[{"src":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAgAAAAIACAYAAAD0eNT6AAAfuklEQVR42u3dT4yV5b3A8bPUBWF6L3BvucWwM4Rw0aHttE6n9B9toYj/GBH/MLZXEocYSUjcTCRsXBKJboyJxoUS44YFMXGDJiYmBjOxibgxUVYksxuTRhYa8b2/Rx8q4DDODOec93nf9/Mmn2T6Rzw85zy/37cD0l7P07dnw8P/NxI2hq1hIuwKk2EqPB4Oh6fCTDgajoUKoKOO5Vk4k2fj4Twrp/Ls3JVn6dY8W0dsGk/di351uDVsD3vDdHg6PBteCafCmXA2fBzOh7kwH74IX4avwzcGANBh3+RZ+GWejfN5Vp7Ps/NsnqWn8mx9Ns/a6Tx7t+dZvNpm8gxq4W8I42FfOBKOh5P5g/lR/sB+5TIDDNxXeeZ+lGfwyTyTj+QZnWb1BpvLs9KFvyaMhf35W1MvhrfCufC5CwhQnM/zjH4rz+yZPMPTLF9js3kWW/q3hB3hUDgRTudvQV10sQAa52Ke4afzTD+UZ/wtNp4nLf31+QPxZHghvBMuuDgArXMhz/gX8sxPs3+9Tdippf+Pm8NYOBieC2+HuVAB0AlzefY/l3dB2gk325BtXfwP/WND2BOOhVPh01AB0Gmf5p1wLO8Iv4GwRYt/c5gKz4f3wkUfeACucTHviOfzzthsgzZ38Y+G6fBKOOfDDcASncu7I+2QURu1OYt/W3ginPRtfgBu8JcHTuadss2GLXfxb8m19lo474MLQJ+cz7sl7ZgtNm45i39j/vWal8MnPqgADMgnedeknbPRBq5v8a/Kv2PzRPjQBxOAIfkw7560g1bZyMNd/mNhJpwJl3wYARiyS3kHpV00ZjMPfvGvz996eTXM+QACULO5vJPSbvInCw5o+U+EZ8IHPnAAFOaDvKMmbOz+Lf614UB4Pcz7kAFQqPm8q9LOWmuD39Dy//toOBreDxUANMD7eXf5Q4RW8vzswb/vDi+GC6ECgAa5kHfYbht96Yt/XXgsnPYBAqDhTuedts6GX3z5bwoz4awPDQAtcTbvtk02/cLLfzwcD5/5sADQMp/lHTdu41+9/HeGl8K8DwkALTWfd91Om/+75T8Z3giXfDgAaLlLeedNdnnx3xQOhDd9IADomDfzDrypa8t/VTgYzvgQANBRZ/IuXNWV5T8SpsO73nwAOu7dvBNHurD8D4X3vOkA8K338m4cafO3/actfwBYMAKmW/fLAT978NGbwsHwbqgAgB94N+/K9vzGwJ/tf/RAOBMqAOC60q480JblPxne9KYCwJKknTnZ9OW/M7zhzQSAZUm7c2dTl/94eClc8kYCwLJcyjt0vGnLf1M4Hua9iQCwIvN5l25qyvJfF2bCZ948ALghn+Wduq4JAfBYOOtNA4C+SDv1sdKX/+5w2psFAH2VduvuUpf/aHjRmwQAA5F27Ghpy39tOBoueIMAYCAu5F27trQ/6e99bw4ADFTatQcKWf5TE+H1UAEAA5d27kS9y/+BqfXhmTAfKgBg4Obz7l1fZwBMhQ+8GQAwVGn3TtW1/MfCq94EAKhF2sFjw17+q8JMmPMGAEAt5vIuXjXMANgTzjh8AKhV2sV7hrX8N4YT4ZKDB4BaXco7eeOwfuPfhw4dAIrw4cB/Q2D8DbaElx02ABQl7eYtgwyA6fCJgwaAoqTdPD2o5b8tvOaQAaBIaUdvG0QAPBHOO2AAKFLa0U/0efkfGA0nQwUAFCvt6v79Xwb/z74D0+HTUAEAxUq7erpfy39zeMWhAkAjpJ29uR8BMBXOOVAAaIS0s6dudPlvCM87TABolLS7N9xIAOwJ7zlIAGiUtLv3rHT53xyOhYsOEgAa5WLe4TevJADGwimHCACNlHb42EoC4KB/9A9YPfor5wDN/UcCDy53+a8Pzzk86NaiXy7nBsVLu3z9cgJgR3jbwUG7VRdnV7T4hQA0RtrlO5YTAE+GOQcH7Vn01+rH4hcCULy0y59c4vJ/5JbwQqiA5lpo6Q9y+X8fAc4eCpN2+i0/HgD3P7IjvBMqoHkWW/yDXv7/jgDvA5Qk7fQdSwmAQ+GCAwPLXwRAK6SdfujHlv+acMJhgeUvAqBV0m5fs1gAjIXTDgras/jrWv4iAIqSdvvYYgGwP3zsoMDyFwHQKmm3718sAGbCRQcFAkAAQKuk3T5zveW/IbzokMDyFwHQSmnHb1goAMbDWw4I2rH8BQBwjbTjxxcKgH3hnAMCy18EQCulHb9voQA4Ej53QCAABAC0UtrxR65d/qvDcYcD7Vj+AgC4jrTrV18RAA/fGk6GCihX8wPAewg1S7v+1isDYHs442BAAAgAaLW067d/HwCTD+8NH4UKKNNyln+xAeB9hLqlXb/3ygCYDnMOBtoRACUufxEARUi7fvrKAHg6fOVgwHcALH9otbTrn768/EfCsw4FBIAAgE5IO38kBcDG8IoDAQEgAKAT0s7fmAJgazjlQEAACADohLTzt6YAmAhnHAi0Z/kLAGARaedPpADYFc46EPAdAAEAnZB2/q4UAJPhYwcCvgtg+UMnpJ0/mQJgKpx3ICAABAB0Qtr5UxEADz0e5kIFlGslAVBKBHj/oChp5z+eAuBwmHcgIAAEAHRC2vmHe+v3PvRU+CJUQLlWGgB1R4D3DoqTdv5TKQBmwpcOBESA5Q+dkHb+TAqAo+FrBwLtDoBhR4D3C4qVdv7RFADHwjcOBNofAMOKAO8VFC3t/GM9BwEiwPKH7hEA0MEAGFQEeH9AAAANiIB+hUD6cbwvIACAhkXASkPg8l/r/QABADQ4Aq4XBov9594HEABACwPgx3gfoLEB8GAFNFe9y9/5Q1MJABACFj90MgDuiy+AVhjK8nfO0AoCAESA5Q8CABACFj8IAKCzMeDcQAAALQ4D5wACAAAQAACAAAAABAAA0OgA2F8BAN0iAABAAAAA3QiAe+MLAKBTBAAACADa4Ns/3c05AOYKAqA7F/QHf567cwHMFQRAty6pywqYKwgAFxXAXEEAdOWSuqwsZvRRZ4C5IgBQ6jR2idfF+ZsrCABcVFq65MWBuWKutDYAHqhoh4UvqXNpmtFH28v7a65QDgHQIv/650PfShf08tfOxcIXBJgrCICOXNQrORcLXxBgrrBgAPz0ngcq2mGhi+pcynD7FMvlc2OuMFgCwEXF0hcDmCsCABeVLi399Ou6YgBzRQDgotKR/6W/0O/s9p0BzBUBgItKi7/Fv9g/2+2XCDBXBAAuKi39tf02BoAQMFcQAC6qi2rpr3D5tyUCxIC5ggBwUV1Ui79j3wEQAuYKAsBFdVEtfgEgBMwVFg+AfRXtsPBFdS7LcftUNyy8/Lvxc/c5N1f4jgBwUenY8r82BLr48/Z5N1cQAC4qnVyACAFzhd5P744vaIUFL6pzua7bD8B33AdzpYsEgItq8YMQMFcEAC6q5Y8IwFwRALioFn+rpc+IcxAC5ooAwEW1/Duy9K/H+YgAc0UA4KJa/B1b/iJACJgrAgAX1fLv6PIXASLAXBEANPRiXo/lb/kvl3PrZgSYKwKAllzQLl1YC0oACAFzhWUFwP0VzXAjF/SHF7ZdZ2MpCYDhR4C50va50nYCoIOXtG2X1TLq//IXAd2IAHNFADiIDl7SNlxWC8h3AISAuYIAsPw7dlktHQEgAswVbjQA7oovKNZQLmrDzuT2R/axTCsKAOe2bOZKc+dKFwmAjl/Spl1WS2Y4EeC82hsB5goCwCVt3GW1XIYTAc6pvRFgriAABEDjLqqlMpwIcD7tjgBzBQFg+TfqslomAkAEmCsIAAHQsYtqiQgAEWCuIAAs/w5dVotDAAgBcwUBIAA6dlEtCwEgAswVhhIAkxXlKOOi1nsGtz9yPwO0eAA4n0EyVyiJALD8i7qsloQAEAHmCgJAAHTsoloOAkAEmCsIAAHQsYtqKQgAEWCuMOQA+O89kxVlKOmiDvPnfdvD9zNEi73vzme4zBXqJAAEQK0X1RIQACLAXEEACICOXVTDXwAw+AgQAAgAAVDURTX0BQDDiQABgAAQAMVcVMNeADC8CBAACABLv5jLa9ALAAYbAF2cKwgAAVD4RTXkBQCDjwABgAAQAEVdVMNdADCcCBAALDEA9lbUp1kXdeU/z9senqQQiweA8ymFucKgCQABIAAEgAAQAAJAACAA+n9RDXMBwHAjQAAgAARA7RfVEBcADD8CBABLC4A74wtq06iLusyf220PTVKgRQPA+RTJXGEQBIAAEAACQAAIAAEgABAA/bmohrYAoL4IEAAIAAFQy0U1rAUA9UaAAEAANFh1cbY2N/raDWoBQBm/FNCmuYIAEACFX1RDWgBQbgQIAASAABjIRTWcy1vog+LcmxkBAgABIAAEgGUvCgSAABAA91WUp96LuvzXe9tDexmAJv1mrh8GgfdvkLowVxgsASAABIClLwYEgAAQAAiAWcvf0hcDLY0AAYAAEAACwNIXAwJAAHQ+AHbHFxSn1ou6jNd524N7WSaLf4EQ8LlYsTbOFYZDAAiAFV9Uw9fSFwPNigABgAAQAALA4hcCAkAACACHIACWf1ENXYtfCDQvAgQAAkAACACLXwgIAAEgAByCAFjeRTVsLX8R0MwIEAAIAAEgACx+ISAABIAAcAgCYOkX1ZC1+IVAcyNAAHBNANxbUZ56L+r1X9dtD95HsHxLigCfxys1ca5QDwEgAASA5S8CBIAAEAAIgFnL3+IXAi2NAAGAABAAAsDyFwECQAB0PQD+62/3VpSnzou60OvZuv++zrJUm6fLn9fLmjBXqJcAEAACwOIXAgJAAAgABMCs5W/5i4CWRoAAQAAIAAFg+YsAASAABIBDEAACwPIXAQJAAAgABIDljwhoZQQIAASAABAAlr8IEAACQADcU1Geei/q969j6/57W89S7GIE3NsZJc4VyiAABMB1L6rljwhoVwQIAASAABAAlj8digABgAAQAALA8qeDESAAEAACYMkX1fJHBLQvAgQAVwfArviC4tR6UXfdY/kjAtoWAAXMFcoiAASAAAABIAAEAAJg1vJHBLSUAEAACIDOBYDlhggQAAgAAdCxALDUEAECAAEgAAQACAABgAAQAG0PAMsMESAAuG4A3F1RnnoD4J5WsMS48Qi4p1XqDQBzvTQCQAC0MgAsL0SAAEAACAABAAJAACAABEDbA8DSQgQIAASAABAAIAAEAAJAALQ9ACwrRIAAYKkBsDO+oDi1BsAD9zSSJcXAI6Chd+OyWgPAXC+OABAAAgAEgAAQAAiAWcsfWhoBAgABIAAEAAgAASAAHIIAaHYAWEqIAAGAABAAAgAEgABgaQFwV0V56g2AuxvDMqK+CLi7ceoNAHO9NAJAAAgAEAACQAAgAAQACAABIAAQAJY/tCYCBAACQAAIABAAAkAAOAQB0LwAsHwQAQKAGwyAdX+9q6I8dV7U/913d/EsHkrRhPtyWZ1zxVwvjwAQAAIABIAAEADUxYCz/BEBXbor5r4AQAAIAASAAEAACADDTQAgAAQAAkAAGG6WPyJAADCoANhTUb+yB9tdxbBocE/acV/M/foJAAEgAEAACAABgAAod7BZMogAAYAAEAACANwVAYAAaJ96/yCgu3w7E1ryywBXqvcPAjLXBQACQAAgAAQABQTAX+ILilNrANx/V3EsFxoTAQXen8tqDQBzvTgCQAAIABAAAkAAIAAEAAgAASAAEAACAASAABAACAABAAJAAAgABIDlDw2KAAHANQFwZ0V5uhwA1w5RC4UmB0BJUVBvAJjrpREAAmDoAWBBQD3fMRAACAABMPQAMOSh/hgQAAgAATC0ADDQoZwQEAAIAAEw8AAwwKG8EBAACAABMLAAMLCh3BAQAFwdAH+OLyhOrQEwedeKGNIw4AhY4d28rNYAMNeLIwAEQF8CwHCG8iNAACAABEBfA8BQhmZEgABAAAiAvgWAYQzNiQABgAAQAH0JAEMYmhUBAgABIABuOAAMX2heBAgArgmA3RXlqTcA9izK0IXSImDPktQbAOZ6aQSAAFhWABi20NwIEAAIAAEgAEAACAAB4BAEwNICoI1Ds85zpl5djAABgAAQAAJAAAgAASAABIBDEAA/HgBt/tapZWj5dyUCBABXBcDaHbsrylPnRd2yd88PCAAEQDMsdH8vq/PMzfXyCAAB8KMB0IXfQGUpWv5diAABgAAQAAJAAAgAASAABIBDEADXD4Au/WNUlqPl3/YIEAAIAAEgAASAABAAAkAAOAQBIAAEgAAQAAKggwHwt4ry1BsAd36ri3+amiVp+bcrAu68Sr0BYK6XRgAIAAEgAASAABAAAgABIAAQAAJAAAgABIAAQAAIAAEgABAAAgABIAAEgABAAAgABIAAEACNDYA/xRcUp9aLGn//LfcJAARA4wMg7vFlJcwVyiIABIAAEAACQAAIAAGAAOh2AIgAAdDWCBAACAABsOSLeuX/ergeiwXqtZR7WtJcQQAgAAABgABAAAACgCEHwK6K8tR7Ub9/HVvu270oAxjqDoDF72iJc4UyCAABIABAAAgAAYAAEAAgAASAAKDzAfBjEWAAQ7kBUPJcQQAgAAABgABAAAACAAEgAIq5qAIAmhUATZgr1B0Af4wvKE6tF3WB17Pl3t0LMoCh5gC4zt1swlyhXgJAACz5ogoAaEYANGmuIAAQAIAAQABQ6kUVAFB2ADRxriAAEACAAGB4AbCzojz1XtTrv64t9/7tKgYw1B0AV9/JJs4V6iEABMCyL6oAgDIDoMlzBQGAAAAEAAJAAJR6UQUAlBUAbZgrCAAEACAAEAACoNSLKgCgjABo01xBAAgAAQAIAAYZAGv+sLOiPHVe1Ka8TmC2lXOF4RAAAkAAgAAQAAIAASAAQAAIAAGAABAAIAAEQFsD4K8V5an3ojbjdQKzrZwrDIcAEAACAASAABAACAABAAJAAAgABIAAAAEgAAQAAkAAgAAQAAIAAWAAgwAQAAIAAQC4rwJAACAAAPdVABQcAL+PLyhOrRe1Ia8TmG3lXGE4BIAAaNRAGfn5HbWzdMrVxc+HAEAACAABIAAEgAAQAAgAASAABIAAEAACgEUD4C8V5an3opb7OgUAPh/Nua8rfZ0MhwAQAAJAAAgAASAABAACQAAIAAEgAASAAEAACAABIAAEgAAQAAgAASAABIAAEAACAAFgwCMABIAAEAAIAAMeAeC+CgABgAAw4PH5EAACoOAA+F18QXFqvagFv04BgM9Hc+7rSl8nwyEABEBjBkoJw10AWP4CQAAIAASAAEAACAABIAAQAAY8AkAACIBGBcCfK8pT70Ut83UKAHw+mnNfb+R1MhwCQAAIAAEgAASAABAACAABIAAEgAAQAAIAASAABIAAEAACQAAgAEp6nYAAQAAIAAEAAkAAIAAEgAAAASAAEAACQACAABAAXB0A/7n9zxXlqfOiNuV1ArOtnCsMhwAQAALA71z3T1UIAAEgABAAAkAACAABIAAEAAJAAAgAASAABEBbA2BHRXnqvajNeJ0CQAAw28q5wnAIAAEgAASAABAAAkAAIAAEgAAQAAJAAAgABIAAEAACQAAIAAGAABAAAkAACAABIAAQAAawABAAAkAACAAEAAJAALivAkAAIAAQAALAfRUABQfAb+MLilPrRW3I6xQAAoDZVs4VhkMACAABIAAEgAAQAAIAASAABIAAEAACQAAgAASAABAAAkAAtDUA/lRRnnovajNepwAQAMy2cq4wHAJAAAgAASAABIAAEAAIAAEgAASAABAAAgABIAAEgAAQAAJAACAABIAAEAACQAAIAASAASwABIAAEAACAAGAABAA7qsAEAAIAASAAHBfBYAAQAAgAASAAKCkAJiILyhOrRe1Ia9TAAgAZls5VxgOASAABIAAEAACQAAIAASAABAAAkAACICOBMAfK8pT70VtxusUAAKA2VbOFYZDAAgAAWD5CwABIAAEAAJAAAgAASAABIAAQAAIAAEgAASAABAACAABIAAEgAAQAAIAAWAACwABIAAEgABAACAABID7KgAEAAIAASAA3FcBIAAQAAgAASAAKCgA/uM3f6woT50X9V//fGjJDGABIABm3dclMNfLIwAKt5zLDVAac1wAIAAAAUBZAfCHinIZIECzA8AcL5UAEAAAAkAAIAAABIAAQAAACAABgAAAEAACAAEAIAAEAAIAQAAIAAQAIADMcQGAAAAEACUFwHh8Qd/V8ed8A5Smb/9fAvZK3wmAwgMAAAEgAAQAgACgXwHw+4r+c2EB+hkA9kq/CQABACAABAACAEAACAAEAIAAEAAIAAABIAAQAAACQAAgAAAEgAAQAAAIAAEgAAAQACUFwB3xBX3nwgL0MQDslb4TAAIAQAB0MwB+V9F/LixAPwPAXuk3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","sizes":"512x512","type":"image/png"}]}' />
</head>
<body>

  <!-- Header -->
  <header class="header">
    <div class="header-top">
      <button class="icon-btn" id="menuBtn" title="لیستی شارەکان">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
          <line x1="3" y1="6" x2="21" y2="6"></line>
          <line x1="3" y1="12" x2="21" y2="12"></line>
          <line x1="3" y1="18" x2="21" y2="18"></line>
        </svg>
      </button>

      <div class="header-info">
        <div class="city-title" id="headerCityName">سلێمانی</div>
        <div class="gmt-date" id="headerShortDate">11/12/26 GMT +03:00</div>
        <div class="sub-date" id="headerHijriDate">مانگی عەرەبی: ١ رجب ١٤٤٨ هـ . هـ</div>
        <div class="sub-date" id="headerGregorianDate">بەرواری زایینی: هەینی، 11ی کانوونی یەکەم 2026</div>
        <div class="credit-line">ئامادەکردنی: ئەحمەد حەمید ئەحمەد</div>
      </div>

      <div class="header-left-icons">
        <button class="icon-btn" id="calendarQuickBtn" title="هەڵبژاردنی بەروار">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
            <line x1="16" y1="2" x2="16" y2="6"></line>
            <line x1="8" y1="2" x2="8" y2="6"></line>
            <line x1="3" y1="10" x2="21" y2="10"></line>
            <path d="M8 14h.01M12 14h.01M16 14h.01M8 18h.01M12 18h.01M16 18h.01"></path>
          </svg>
        </button>
        <button class="icon-btn" id="headerGpsBtn" title="نوێکردنەوەی GPS">
          <span class="gps-dot" id="gpsIndicator"></span>
        </button>
      </div>
    </div>

    <div class="header-notice" id="gpsNotice">
      شوێنی ئۆتۆماتیکی چالاکە؛ هەر کاتێک شوێنەکەت بگۆڕیت یان بەرنامەکە بکەیتەوە خۆکارانە شوێنەکەت وەردەگرێت.
    </div>

    <div class="header-bottom">
      <div class="status-text" id="statusBadge">ئامادەیە</div>
      <div class="live-clock" id="liveClock">03:01:00 pm</div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="container">
    <!-- Date Picker Row -->
    <div class="controls-row">
      <span class="date-label">بەروار:</span>
      <div class="date-input-wrap">
        <input type="date" id="dateInput" />
      </div>
      <button class="btn-primary" id="todayBtn">ئەمڕۆ</button>
    </div>

    <!-- Location Row -->
    <div class="location-bar">
      <div class="loc-details">
        <div class="loc-title" id="locSubTitle">شوێن (سلێمانی)</div>
        <div class="loc-coords" id="locCoordsText">35.600° N, 45.400° E</div>
      </div>
      <button class="gps-trigger-btn" id="locateNowBtn" title="دۆزینەوەی شوێنی ئێستام بە GPS">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="12" cy="12" r="3"></circle>
          <path d="M12 2v3m0 14v3M2 12h3m14 0h3"></path>
          <circle cx="12" cy="12" r="8"></circle>
        </svg>
      </button>
    </div>

    <!-- Search Row -->
    <div class="search-row">
      <input type="text" class="search-input" id="citySearchInput" placeholder="ناوی شار بنووسە، بۆ نموونە سلێمانی" />
      <button class="btn-primary" id="searchBtn">گەڕان</button>
    </div>

    <!-- Morning Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">بەیانی</h2>
        <div class="card-icon">
          <svg width="32" height="32" viewBox="0 0 36 36" fill="none" stroke="#d99b26" stroke-width="1.8" stroke-linecap="round">
            <path d="M6 25h24"></path>
            <path d="M11 25a7 7 0 0 1 14 0"></path>
            <path d="M18 11v3M9.5 15.5l2.1 2.1M26.5 15.5l-2.1 2.1M6 21h3M27 21h3"></path>
          </svg>
        </div>
      </div>
      <div class="data-row">
        <span class="data-label">تاریکی ئەستێرەیی</span>
        <span class="data-value" id="astroDawn">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">دەستپێکی شەفەقی دەریایی</span>
        <span class="data-value" id="nauticalDawn">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">دەستپێکی شەفەقی شارستانی</span>
        <span class="data-value" id="civilDawn">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">هەڵاتنی خۆر</span>
        <span class="data-value" id="sunriseTime">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">کۆتایی کاتی زێڕین</span>
        <span class="data-value" id="goldenEndMorning">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">نیوەڕۆی خۆر</span>
        <span class="data-value" id="solarNoonTime">--:--</span>
      </div>
    </section>

    <!-- Evening Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">ئێوارە</h2>
        <div class="card-icon">
          <svg width="32" height="32" viewBox="0 0 36 36" fill="none" stroke="#4f5d95" stroke-width="1.8" stroke-linecap="round">
            <path d="M6 25h24"></path>
            <path d="M11 25a7 7 0 0 1 14 0"></path>
            <path d="M18 11v3M9.5 15.5l2.1 2.1M26.5 15.5l-2.1 2.1M6 21h3M27 21h3"></path>
          </svg>
        </div>
      </div>
      <div class="data-row">
        <span class="data-label">دەستپێکی کاتی زێڕین</span>
        <span class="data-value" id="goldenStartEvening">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">ئاوا بوونی خۆر</span>
        <span class="data-value" id="sunsetTime">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">کۆتایی شەفەقی شارستانی</span>
        <span class="data-value" id="civilDusk">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">کۆتایی شەفەقی دەریایی</span>
        <span class="data-value" id="nauticalDusk">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">کۆتایی شەفەقی ئەستێرەیی</span>
        <span class="data-value" id="astroDusk">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">نیوەشەوی خۆر</span>
        <span class="data-value" id="solarMidnightTime">--:--</span>
      </div>
    </section>

    <!-- Sun Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">خۆر</h2>
        <div class="card-icon">
          <svg width="32" height="32" viewBox="0 0 36 36" fill="none" stroke="#d99b26" stroke-width="1.8" stroke-linecap="round">
            <circle cx="18" cy="18" r="6.5"></circle>
            <path d="M18 5v3M18 28v3M5 18h3M28 18h3M8.8 8.8l2.1 2.1M25.1 25.1l2.1 2.1M27.2 8.8l-2.1 2.1M10.9 25.1l-2.1 2.1"></path>
          </svg>
        </div>
      </div>
      <div class="data-row">
        <span class="data-label">درێژی ڕۆژ</span>
        <span class="data-value" id="dayLength">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">لاری خۆر</span>
        <span class="data-value" id="sunDeclination">--°</span>
      </div>
      <div class="data-row">
        <span class="data-label">بەرزی خۆر لە نیوەڕۆ</span>
        <span class="data-value" id="noonAltitude">--°</span>
      </div>
      <div class="data-row">
        <span class="data-label">ئاراستەی خۆر لە نیوەڕۆ</span>
        <span class="data-value" id="noonAzimuth">180.0°</span>
      </div>

      <div class="sun-extra open" id="sunExtraRows">
        <div class="data-row">
          <span class="data-label">ئاراستەی خۆر لە ئێستا</span>
          <span class="data-value" id="currentSunAzimuth">--°</span>
        </div>
        <div class="data-row">
          <span class="data-label">بەرزی خۆر لە ئێستا</span>
          <span class="data-value" id="currentSunAltitude">--°</span>
        </div>
      </div>

      <button class="expand-btn rotated" id="toggleSunMore" title="زانیاری زیاتر">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </button>
    </section>

    <!-- Prayer Times Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">کاتەکانی نوێژ</h2>
        <div class="card-icon">
          <svg width="30" height="30" viewBox="0 0 36 36" fill="#222526">
            <path d="M21 7a11 11 0 1 0 9.5 16.5A9.2 9.2 0 1 1 21 7z"></path>
            <polygon points="24,13 24.9,15.3 27.4,15.4 25.5,17 26.1,19.4 24,18.1 21.9,19.4 22.5,17 20.6,15.4 23.1,15.3"></polygon>
          </svg>
        </div>
      </div>
      <div class="data-row">
        <span class="data-label">نوێژی بەیانی / دەستپێکی شەفەقی دەریایی</span>
        <span class="data-value" id="prayerFajr">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">نوێژی نیوەڕۆ / نیوەڕۆی خۆر</span>
        <span class="data-value" id="prayerDhuhr">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">نوێژی عەسر / سێبەری یەک هێندە</span>
        <span class="data-value" id="prayerAsr">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">نوێژی ئێوارە / ئاوا بوونی خۆر</span>
        <span class="data-value" id="prayerMaghrib">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">نوێژی خەوتنان / کۆتایی شەفەقی ئەستێرەیی</span>
        <span class="data-value" id="prayerIsha">--:--</span>
      </div>
      <div class="card-note">
        کاتەکان بە پێی ڕووداوە ئەستێرەناسییەکان دیاری دەکرێن: بەیانی لە دەستپێکی شەفەقی دەریایی، نیوەڕۆ لە نیوەڕۆی خۆر، ئێوارە لە ئاوا بوونی خۆر، خەوتنان لە کۆتایی شەفەقی ئەستێرەیی. عەسر بە پێوەری سێبەری یەک هێندە هەژمار دەکرێت.
      </div>
    </section>

    <!-- Moon Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">مانگ</h2>
        <div class="card-icon" id="moonIconWrap"></div>
      </div>
      <div class="data-row">
        <span class="data-label">هەڵاتنی مانگ</span>
        <span class="data-value" id="moonriseTime">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">ئاوا بوونی مانگ</span>
        <span class="data-value" id="moonsetTime">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">قۆناغی مانگ</span>
        <span class="data-value rtl-val" id="moonPhaseName">مانگی بەرەو زیادبوون</span>
      </div>
      <div class="data-row">
        <span class="data-label">ڕادەی ڕووناکی</span>
        <span class="data-value" id="moonIllumination">--%</span>
      </div>
      <div class="data-row">
        <span class="data-label">بەرزی مانگ لە ئێستا</span>
        <span class="data-value" id="moonCurrentAlt">--°</span>
      </div>
      <div class="card-note">
        قۆناغی مانگ و ڕووناکییەکەی بە پێی بەرواری هەڵبژێردراو هەژمار دەکرێت. لە ئیسلامدا مانگی عەرەبی لە ئێواراندا ئەگۆڕدرێت (لەگەڵ ئاوابوونی خۆردا).
      </div>
    </section>

    <!-- Moon Phases Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">قۆناغەکانی مانگ</h2>
      </div>
      <div class="phases-grid" id="moonPhasesGrid"></div>
    </section>

    <!-- Milky Way Card -->
    <section class="card">
      <div class="card-header">
        <h2 class="card-title">ناوەندی ڕێگای شیری</h2>
        <div class="card-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#222526" stroke-width="1.8">
            <path d="M12 2L14.8 9.2L22 12L14.8 14.8L12 22L9.2 14.8L2 12L9.2 9.2L12 2Z"></path>
          </svg>
        </div>
      </div>
      <div class="data-row">
        <span class="data-label">هەڵاتنی ناوەندی ڕێگای شیری</span>
        <span class="data-value" id="gcRise">--:--</span>
      </div>
      <div class="data-row">
        <span class="data-label">ئاوا بوونی ناوەندی ڕێگای شیری</span>
        <span class="data-value" id="gcSet">--:--</span>
      </div>
      <div class="card-note">
        داتای خۆر، مانگ و ناوەندی ڕێگای شیری بە شێوەی خۆکار بەپێی شوێن و بەروار نوێ دەکرێتەوە.
      </div>
    </section>

    <!-- Bottom Time Card -->
    <section class="card footer-card" id="bottomTimeCard">
      لە کاتی 15:01
    </section>

    <div class="footer-caption">
      Ahmad Hamid Ahmad • نوێکردنەوەی خۆکار بە کاتی ئامێر و شوێنی دیاریکراو
    </div>
  </main>

  <!-- Cities Modal -->
  <div class="modal-backdrop" id="citiesModal">
    <div class="modal-sheet">
      <div class="modal-header">
        <strong style="font-size: 1.05rem;">هەڵبژاردنی خێرای شارەکان</strong>
        <button class="btn-primary" id="closeModalBtn" style="height: 34px; padding: 0 12px; font-size: 0.85rem;">داخستن</button>
      </div>
      <div class="city-list" id="quickCitiesList"></div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. Offline Kurdish & Regional Cities Database
    // =========================================================================
    const CITIES_DB = [
      { name: "سلێمانی", aliases: ["sulaymaniyah", "sulaimani", "slemani", "سليماني"], lat: 35.600, lon: 45.400 },
      { name: "هەولێر", aliases: ["erbil", "hawler", "arbil", "اربيل", "هولير"], lat: 36.191, lon: 44.009 },
      { name: "دهۆک", aliases: ["duhok", "dohuk", "دهوك"], lat: 36.866, lon: 42.988 },
      { name: "کەرکووک", aliases: ["kirkuk", "karkuk", "كركوك"], lat: 35.468, lon: 44.392 },
      { name: "هەڵەبجە", aliases: ["halabja", "حلبجة"], lat: 35.178, lon: 45.986 },
      { name: "زاخۆ", aliases: ["zakho", "زاخو"], lat: 37.144, lon: 42.681 },
      { name: "سۆران", aliases: ["soran", "سوران"], lat: 36.652, lon: 44.541 },
      { name: "ڕانیە", aliases: ["ranya", "rania", "رانية"], lat: 36.257, lon: 44.882 },
      { name: "قەڵادزێ", aliases: ["qaladiza", "qaladze"], lat: 36.183, lon: 45.125 },
      { name: "کۆیە", aliases: ["koya", "koysinjaq", "كوية"], lat: 36.082, lon: 44.628 },
      { name: "چەمچەماڵ", aliases: ["chamchamal", "جمجمال"], lat: 35.533, lon: 44.833 },
      { name: "کەلار", aliases: ["kalar", "كلار"], lat: 34.629, lon: 45.322 },
      { name: "دەربەندیخان", aliases: ["darbandikhan", "دربندخان"], lat: 35.113, lon: 45.689 },
      { name: "پێنجوێن", aliases: ["penjwen", "penjwin"], lat: 35.621, lon: 45.949 },
      { name: "دوکان", aliases: ["dukan", "dokan"], lat: 35.954, lon: 44.952 },
      { name: "ئاکرێ", aliases: ["akre", "aqrah", "عقرة"], lat: 36.741, lon: 43.893 },
      { name: "شەقڵاوە", aliases: ["shaqlawa", "شقلاوة"], lat: 36.404, lon: 44.325 },
      { name: "خورماتوو", aliases: ["tuz khurmatu", "khurmatu"], lat: 34.888, lon: 44.632 },
      { name: "خانەقین", aliases: ["khanaqin", "خانقين"], lat: 34.348, lon: 45.390 },
      { name: "بەغدا", aliases: ["baghdad", "بغداد"], lat: 33.315, lon: 44.366 },
      { name: "موسڵ", aliases: ["mosul", "موصل"], lat: 36.340, lon: 43.130 },
      { name: "بەسرە", aliases: ["basra", "بصرة"], lat: 30.508, lon: 47.780 },
      { name: "سنە", aliases: ["sanandaj", "sina", "سنندج"], lat: 35.311, lon: 46.996 },
      { name: "مەهاباد", aliases: ["mahabad", "مهاباد"], lat: 36.763, lon: 45.722 },
      { name: "ورمێ", aliases: ["urmia", "orumiyeh", "اروميه"], lat: 37.552, lon: 45.076 },
      { name: "کرماشان", aliases: ["kermanshah", "كرمانشاه"], lat: 34.314, lon: 47.065 },
      { name: "ئامەد", aliases: ["diyarbakir", "amed"], lat: 37.914, lon: 40.230 },
      { name: "مەککە", aliases: ["makkah", "mecca", "مكة"], lat: 21.422, lon: 39.826 },
      { name: "مەدینە", aliases: ["madinah", "medina", "المدينة"], lat: 24.467, lon: 39.611 },
      { name: "لەندەن", aliases: ["london"], lat: 51.507, lon: -0.127 },
      { name: "ستۆکهۆڵم", aliases: ["stockholm"], lat: 59.329, lon: 18.068 },
      { name: "بەرلین", aliases: ["berlin"], lat: 52.520, lon: 13.405 }
    ];

    // =========================================================================
    // 2. App State
    // =========================================================================
    const state = {
      lat: 35.600,
      lon: 45.400,
      cityName: "سلێمانی",
      selectedDate: new Date(2026, 11, 11),
      isAutoGps: true,
      watchId: null
    };

    const initNow = new Date();
    if (initNow.getFullYear() >= 2024) {
      state.selectedDate = new Date(initNow.getFullYear(), initNow.getMonth(), initNow.getDate());
    }

    // =========================================================================
    // 3. Astronomical Engine (Sun Position Accurate Formulas)
    // =========================================================================
    const RAD = Math.PI / 180;
    const DEG = 180 / Math.PI;

    function toJulian(date) {
      return date.getTime() / 86400000 + 2440587.5;
    }

    function fromJulian(j) {
      return new Date((j - 2440587.5) * 86400000);
    }

    function sunCoords(d) {
      const M = (357.5291 + 0.98560028 * d) * RAD;
      const C = (1.9148 * Math.sin(M) + 0.0200 * Math.sin(2 * M) + 0.0003 * Math.sin(3 * M)) * RAD;
      const P = 102.9372 * RAD;
      const L = M + C + P + Math.PI;
      const e = 23.4397 * RAD;
      const dec = Math.asin(Math.sin(L) * Math.sin(e));
      const ra = Math.atan2(Math.sin(L) * Math.cos(e), Math.cos(L));
      return { dec, ra, L };
    }

    function getSunPosition(date, lat, lon) {
      const lw = -lon * RAD;
      const phi = lat * RAD;
      const d = toJulian(date) - 2451545.0;
      const c = sunCoords(d);
      const gmst = (280.1600 + 360.9856235 * d) * RAD;
      const H = gmst - lw - c.ra;

      const alt = Math.asin(Math.sin(phi) * Math.sin(c.dec) + Math.cos(phi) * Math.cos(c.dec) * Math.cos(H));
      let az = Math.atan2(Math.sin(H), Math.cos(H) * Math.sin(phi) - Math.tan(c.dec) * Math.cos(phi)) + Math.PI;
      az = (az * DEG + 360) % 360;

      return {
        altitude: alt * DEG,
        azimuth: az,
        declination: c.dec * DEG
      };
    }

    function getSunTimesForDate(date, lat, lon) {
      const lw = -lon * RAD;
      const phi = lat * RAD;
      const midUTC = Date.UTC(date.getFullYear(), date.getMonth(), date.getDate(), 12, 0, 0);
      const d = (midUTC / 86400000 + 2440587.5) - 2451545.0;

      const n = Math.round(d - 0.0009 - lw / (2 * Math.PI));
      const ds = 0.0009 + lw / (2 * Math.PI) + n;
      const M = (357.5291 + 0.98560028 * ds) * RAD;
      const C = (1.9148 * Math.sin(M) + 0.0200 * Math.sin(2 * M) + 0.0003 * Math.sin(3 * M)) * RAD;
      const P = 102.9372 * RAD;
      const L = M + C + P + Math.PI;
      const Jtransit = 2451545.0 + ds + 0.0053 * Math.sin(M) - 0.0069 * Math.sin(2 * L);
      const dec = Math.asin(Math.sin(L) * Math.sin(23.4397 * RAD));

      function hourAngle(hDeg) {
        const h0 = hDeg * RAD;
        const cosW = (Math.sin(h0) - Math.sin(phi) * Math.sin(dec)) / (Math.cos(phi) * Math.cos(dec));
        if (cosW < -1 || cosW > 1) return null;
        return Math.acos(cosW) / (2 * Math.PI);
      }

      function eventPair(hDeg) {
        const w = hourAngle(hDeg);
        if (w === null) return { rise: null, set: null };
        return {
          rise: fromJulian(Jtransit - w),
          set: fromJulian(Jtransit + w)
        };
      }

      const sun = eventPair(-0.833);
      const golden = eventPair(6.0);
      const civil = eventPair(-6.0);
      const nautical = eventPair(-12.0);
      const astro = eventPair(-18.0);

      const noonDate = fromJulian(Jtransit);
      const midnightDate = new Date(noonDate.getTime() + 12 * 3600000);

      const noonAltRad = Math.asin(Math.sin(phi) * Math.sin(dec) + Math.cos(phi) * Math.cos(dec));
      const noonAlt = noonAltRad * DEG;
      const noonAz = (phi >= dec) ? 180.0 : 0.0;

      const zenNoon = Math.abs(phi - dec);
      const asrAlt = Math.atan(1 / (1 + Math.tan(zenNoon)));
      const asrW = hourAngle(asrAlt * DEG);
      const asrDate = asrW !== null ? fromJulian(Jtransit + asrW) : null;

      let dayLenStr = "--:--";
      if (sun.rise && sun.set) {
        const diffMins = Math.round((sun.set - sun.rise) / 60000);
        const h = Math.floor(diffMins / 60);
        const m = diffMins % 60;
        dayLenStr = `${h}:${String(m).padStart(2, "0")}`;
      }

      return {
        astroDawn: astro.rise,
        nauticalDawn: nautical.rise,
        civilDawn: civil.rise,
        sunrise: sun.rise,
        goldenEnd: golden.rise,
        solarNoon: noonDate,
        goldenStart: golden.set,
        sunset: sun.set,
        civilDusk: civil.set,
        nauticalDusk: nautical.set,
        astroDusk: astro.set,
        solarMidnight: midnightDate,
        dayLength: dayLenStr,
        declination: dec * DEG,
        noonAltitude: noonAlt,
        noonAzimuth: noonAz,
        asrTime: asrDate
      };
    }

    // Moon Calculations
    function moonCoords(d) {
      const L = (218.316 + 13.176396 * d) * RAD;
      const M = (134.963 + 13.064993 * d) * RAD;
      const F = (93.272 + 13.229350 * d) * RAD;

      const l = L + 6.289 * RAD * Math.sin(M);
      const b = 5.128 * RAD * Math.sin(F);
      const dt = 385001 - 20905 * Math.cos(M);

      const e = 23.4397 * RAD;
      const ra = Math.atan2(Math.sin(l) * Math.cos(e) - Math.tan(b) * Math.sin(e), Math.cos(l));
      const dec = Math.asin(Math.sin(b) * Math.cos(e) + Math.cos(b) * Math.sin(e) * Math.sin(l));

      return { ra, dec, dist: dt };
    }

    function getMoonPosition(date, lat, lon) {
      const lw = -lon * RAD;
      const phi = lat * RAD;
      const d = toJulian(date) - 2451545.0;
      const c = moonCoords(d);
      const gmst = (280.1600 + 360.9856235 * d) * RAD;
      const H = gmst - lw - c.ra;

      let alt = Math.asin(Math.sin(phi) * Math.sin(c.dec) + Math.cos(phi) * Math.cos(c.dec) * Math.cos(H));
      alt = alt - Math.asin(6378.14 / c.dist) * Math.cos(alt);
      return alt * DEG;
    }

    function getMoonIllumination(date) {
      const d = toJulian(date) - 2451545.0;
      const s = sunCoords(d);
      const m = moonCoords(d);
      const sdist = 149598000;

      const phi = Math.acos(Math.sin(s.dec) * Math.sin(m.dec) + Math.cos(s.dec) * Math.cos(m.dec) * Math.cos(s.ra - m.ra));
      const inc = Math.atan2(sdist * Math.sin(phi), m.dist - sdist * Math.cos(phi));
      const angle = Math.atan2(
        Math.cos(s.dec) * Math.sin(s.ra - m.ra),
        Math.sin(s.dec) * Math.cos(m.dec) - Math.cos(s.dec) * Math.sin(m.dec) * Math.cos(s.ra - m.ra)
      );

      const fraction = (1 + Math.cos(inc)) / 2;
      const phase = 0.5 + 0.5 * inc * (angle < 0 ? -1 : 1) / Math.PI;
      return { fraction, phase: (phase + 1) % 1 };
    }

    function getMoonTimes(date, lat, lon) {
      const base = new Date(date.getFullYear(), date.getMonth(), date.getDate(), 0, 0, 0);
      const hc = 0.133;
      let h0 = getMoonPosition(base, lat, lon) - hc;
      let rise = null, set = null;

      for (let i = 1; i <= 24; i += 2) {
        const h1 = getMoonPosition(new Date(base.getTime() + i * 3600000), lat, lon) - hc;
        const h2 = getMoonPosition(new Date(base.getTime() + (i + 1) * 3600000), lat, lon) - hc;

        const a = (h0 + h2) / 2 - h1;
        const b = (h2 - h0) / 2;
        const xe = -b / (2 * a);
        const ye = (a * xe + b) * xe + h1;
        const d = b * b - 4 * a * h1;
        let roots = 0, x1 = 0, x2 = 0;

        if (d >= 0) {
          const dx = Math.sqrt(d) / (Math.abs(a) * 2);
          x1 = xe - dx;
          x2 = xe + dx;
          if (Math.abs(x1) <= 1) roots++;
          if (Math.abs(x2) <= 1) roots++;
          if (x1 < -1) x1 = x2;
        }

        if (roots === 1) {
          if (h0 < 0) rise = i + x1;
          else set = i + x1;
        } else if (roots === 2) {
          rise = i + (ye < 0 ? x2 : x1);
          set = i + (ye < 0 ? x1 : x2);
        }

        if (rise !== null && set !== null) break;
        h0 = h2;
      }

      return {
        rise: rise !== null ? new Date(base.getTime() + rise * 3600000) : null,
        set: set !== null ? new Date(base.getTime() + set * 3600000) : null
      };
    }

    function getUpcomingMoonPhases(baseDate) {
      const synodic = 29.53058867;
      const knownNewMoon = Date.UTC(2000, 0, 6, 18, 14, 0);
      const startMs = Date.UTC(baseDate.getFullYear(), baseDate.getMonth(), baseDate.getDate(), 0, 0, 0);
      const cycles = (startMs - knownNewMoon) / (synodic * 86400000);
      const baseCycle = Math.floor(cycles);

      const targets = [
        { q: 0.25, name: "نیوە مانگی یەکەم", type: "first" },
        { q: 0.50, name: "مانگی تەواو", type: "full" },
        { q: 0.75, name: "نیوە مانگی دووەم", type: "last" },
        { q: 1.00, name: "مانگی نوێ", type: "new" },
        { q: 1.25, name: "نیوە مانگی یەکەم", type: "first" }
      ];

      const results = [];
      for (const t of targets) {
        let k = baseCycle + t.q;
        let ms = knownNewMoon + k * synodic * 86400000;
        if (ms < startMs) {
          ms += synodic * 86400000;
        }
        results.push({
          name: t.name,
          type: t.type,
          date: new Date(ms)
        });
      }
      results.sort((a, b) => a.date - b.date);
      return results.slice(0, 5);
    }

    // Galactic Center Rise / Set (RA = 17h 45m 40s, Dec = -29° 00' 28")
    function getGalacticCenterTimes(date, lat, lon) {
      const raGC = (17 + 45 / 60 + 40 / 3600) * 15 * RAD;
      const decGC = -(29 + 28 / 3600) * RAD;
      const phi = lat * RAD;
      const lw = -lon * RAD;

      const cosH = -Math.tan(phi) * Math.tan(decGC);
      if (cosH < -1 || cosH > 1) return { rise: null, set: null };
      const H = Math.acos(cosH);

      const midUTC = Date.UTC(date.getFullYear(), date.getMonth(), date.getDate(), 0, 0, 0);
      const d0 = (midUTC / 86400000 + 2440587.5) - 2451545.0;
      const gmst0 = ((280.1600 + 360.9856235 * d0) % 360 + 360) % 360 * RAD;

      function lstToDate(lstTarget) {
        let diff = (lstTarget - gmst0 + lw) % (2 * Math.PI);
        if (diff < 0) diff += 2 * Math.PI;
        const solarHours = (diff * DEG / 15) / 1.002737909;
        return new Date(midUTC + solarHours * 3600000);
      }

      return {
        rise: lstToDate(raGC - H),
        set: lstToDate(raGC + H)
      };
    }

    // =========================================================================
    // 4. Kurdish Date & Hijri Formatting (Switches at Sunset / Maghrib!)
    // =========================================================================
    const KURDISH_DAYS = ["یەکشەممە", "دووشەممە", "سێشەممە", "چوارشەممە", "پێنجشەممە", "هەینی", "شەممە"];
    const KURDISH_MONTHS = [
      "کانوونی دووەم", "شوبات", "ئازار", "نیسان", "ئایار", "حوزەیران",
      "تەمموز", "ئاب", "ئەیلوول", "تشرینی یەکەم", "تشرینی دووەم", "کانوونی یەکەم"
    ];
    const HIJRI_MONTHS = [
      "محەڕەم", "سەفەر", "ڕەبیعولئەووەڵ", "ڕەبیعولئاخیر",
      "جومادەلئەووەڵ", "جومادەلئاخیر", "رجب", "شەعبان",
      "ڕەمەزان", "شەوال", "زولقەعدە", "زولحیجە"
    ];

    function getKurdishHijri(date, isAfterSunset = false) {
      // Calibrated anchor: Daytime of 11 December 2026 == 1 Rajab 1448 AH; after sunset it becomes 2 Rajab 1448 AH
      const anchorUTC = Date.UTC(2026, 11, 11);
      const targetUTC = Date.UTC(date.getFullYear(), date.getMonth(), date.getDate());
      const diffDays = Math.round((targetUTC - anchorUTC) / 86400000) + (isAfterSunset ? 1 : 0);

      // Total Hijri days from 1 Muharram 1 AH to 1 Rajab 1448 AH
      // 1447 completed years + 6 completed months (177 days) + 1 day
      const anchorTotalHijriDays = Math.round(1447 * 354.367056) + 177 + 1;
      const totalDays = anchorTotalHijriDays + diffDays;

      let year = Math.floor((totalDays - 1) / 354.367056) + 1;
      let startOfYear = Math.round((year - 1) * 354.367056);
      let dayOfYear = totalDays - startOfYear;

      if (dayOfYear <= 0) {
        year -= 1;
        startOfYear = Math.round((year - 1) * 354.367056);
        dayOfYear = totalDays - startOfYear;
      }

      const monthLengths = [30, 29, 30, 29, 30, 29, 30, 29, 30, 29, 30, 29];
      let monthIdx = 0;
      let day = dayOfYear;

      for (let i = 0; i < 12; i++) {
        if (day <= monthLengths[i]) {
          monthIdx = i;
          break;
        }
        day -= monthLengths[i];
        if (i === 11) {
          year += 1;
          monthIdx = 0;
        }
      }

      const toArabicDigits = (num) => String(num).replace(/\d/g, d => "٠١٢٣٤٥٦٧٨٩"[d]);
      return `مانگی عەرەبی: ${toArabicDigits(day)} ${HIJRI_MONTHS[monthIdx]} ${toArabicDigits(year)} هـ . هـ`;
    }

    function formatTime12(date) {
      if (!date || isNaN(date.getTime())) return "—";
      let h = date.getHours();
      const m = date.getMinutes();
      const ampm = h >= 12 ? "pm" : "am";
      h = h % 12;
      if (h === 0) h = 12;
      return `${String(h).padStart(2, "0")}:${String(m).padStart(2, "0")} ${ampm}`;
    }

    function formatShortDate(date) {
      const dd = String(date.getDate()).padStart(2, "0");
      const mm = String(date.getMonth() + 1).padStart(2, "0");
      const yy = String(date.getFullYear()).slice(-2);
      return `${dd}/${mm}/${yy}`;
    }

    function getTimezoneOffsetStr(date) {
      const offsetMin = -date.getTimezoneOffset();
      const sign = offsetMin >= 0 ? "+" : "-";
      const absMin = Math.abs(offsetMin);
      const hh = String(Math.floor(absMin / 60)).padStart(2, "0");
      const mm = String(absMin % 60).padStart(2, "0");
      return `GMT ${sign}${hh}:${mm}`;
    }

    function getMoonPhaseKurdishName(phase) {
      if (phase < 0.03 || phase > 0.97) return "مانگی نوێ";
      if (phase < 0.22) return "مانگی بەرەو زیادبوون";
      if (phase < 0.28) return "نیوە مانگی یەکەم";
      if (phase < 0.47) return "مانگی بەرەو تەواوبوون";
      if (phase < 0.53) return "مانگی تەواو";
      if (phase < 0.72) return "مانگی بەرەو کەمبوون";
      if (phase < 0.78) return "نیوە مانگی دووەم";
      return "هیلالی کۆتایی";
    }

    function renderMoonSVG(type, size = 34) {
      if (type === "full") {
        return `<svg width="${size}" height="${size}" viewBox="0 0 36 36"><circle cx="18" cy="18" r="15" fill="#ebd154" stroke="#999" stroke-width="1.2"/></svg>`;
      }
      if (type === "new") {
        return `<svg width="${size}" height="${size}" viewBox="0 0 36 36"><circle cx="18" cy="18" r="15" fill="#636363" stroke="#999" stroke-width="1.2"/></svg>`;
      }
      if (type === "first") {
        return `<svg width="${size}" height="${size}" viewBox="0 0 36 36">
          <circle cx="18" cy="18" r="15" fill="#636363" stroke="#999" stroke-width="1.2"/>
          <path d="M18 3 A15 15 0 0 1 18 33 Z" fill="#ebd154"/>
        </svg>`;
      }
      if (type === "last") {
        return `<svg width="${size}" height="${size}" viewBox="0 0 36 36">
          <circle cx="18" cy="18" r="15" fill="#636363" stroke="#999" stroke-width="1.2"/>
          <path d="M18 3 A15 15 0 0 0 18 33 Z" fill="#ebd154"/>
        </svg>`;
      }
      return `<svg width="${size}" height="${size}" viewBox="0 0 36 36">
        <circle cx="18" cy="18" r="15" fill="#636363" stroke="#999" stroke-width="1.2"/>
        <path d="M5 24 A15 15 0 0 0 31 24 Q18 20 5 24 Z" fill="#ebd154"/>
      </svg>`;
    }

    // =========================================================================
    // 5. Render UI
    // =========================================================================
    function setTextSafe(id, val) {
      try {
        const el = document.getElementById(id);
        if (el) el.textContent = val;
      } catch (e) {}
    }

    function updateAllUI() {
      const d = state.selectedDate;
      const now = new Date();

      const liveTarget = new Date(
        d.getFullYear(), d.getMonth(), d.getDate(),
        now.getHours(), now.getMinutes(), now.getSeconds()
      );

      let sunTimes = null;
      try {
        sunTimes = getSunTimesForDate(d, state.lat, state.lon);
      } catch (e) {}

      let isAfterSunset = false;
      try {
        if (sunTimes && sunTimes.sunset && !isNaN(sunTimes.sunset.getTime())) {
          const nowMins = now.getHours() * 60 + now.getMinutes() + now.getSeconds() / 60;
          const sunsetMins = sunTimes.sunset.getHours() * 60 + sunTimes.sunset.getMinutes();
          isAfterSunset = nowMins >= sunsetMins;
        }
      } catch (e) {}

      setTextSafe("headerCityName", state.cityName);
      try {
        setTextSafe("headerShortDate", `${formatShortDate(d)} ${getTimezoneOffsetStr(d)}`);
      } catch (e) {}
      try {
        setTextSafe("headerHijriDate", getKurdishHijri(d, isAfterSunset));
      } catch (e) {}
      try {
        setTextSafe(
          "headerGregorianDate",
          `بەرواری زایینی: ${KURDISH_DAYS[d.getDay()]}، ${d.getDate()}ی ${KURDISH_MONTHS[d.getMonth()]} ${d.getFullYear()}`
        );
      } catch (e) {}

      try {
        const yyyy = d.getFullYear();
        const mm = String(d.getMonth() + 1).padStart(2, "0");
        const dd = String(d.getDate()).padStart(2, "0");
        const dateEl = document.getElementById("dateInput");
        if (dateEl) dateEl.value = `${yyyy}-${mm}-${dd}`;
      } catch (e) {}

      try {
        const latDir = state.lat >= 0 ? "N" : "S";
        const lonDir = state.lon >= 0 ? "E" : "W";
        setTextSafe("locSubTitle", `شوێن (${state.cityName})`);
        setTextSafe(
          "locCoordsText",
          `${Math.abs(state.lat).toFixed(3)}° ${latDir}, ${Math.abs(state.lon).toFixed(3)}° ${lonDir}`
        );
      } catch (e) {}

      if (sunTimes) {
        setTextSafe("astroDawn", formatTime12(sunTimes.astroDawn));
        setTextSafe("nauticalDawn", formatTime12(sunTimes.nauticalDawn));
        setTextSafe("civilDawn", formatTime12(sunTimes.civilDawn));
        setTextSafe("sunriseTime", formatTime12(sunTimes.sunrise));
        setTextSafe("goldenEndMorning", formatTime12(sunTimes.goldenEnd));
        setTextSafe("solarNoonTime", formatTime12(sunTimes.solarNoon));

        setTextSafe("goldenStartEvening", formatTime12(sunTimes.goldenStart));
        setTextSafe("sunsetTime", formatTime12(sunTimes.sunset));
        setTextSafe("civilDusk", formatTime12(sunTimes.civilDusk));
        setTextSafe("nauticalDusk", formatTime12(sunTimes.nauticalDusk));
        setTextSafe("astroDusk", formatTime12(sunTimes.astroDusk));
        setTextSafe("solarMidnightTime", formatTime12(sunTimes.solarMidnight));

        setTextSafe("dayLength", sunTimes.dayLength);
        setTextSafe("sunDeclination", `${Number(sunTimes.declination).toFixed(1)}°`);
        setTextSafe("noonAltitude", `${Number(sunTimes.noonAltitude).toFixed(1)}°`);
        setTextSafe("noonAzimuth", `${Number(sunTimes.noonAzimuth).toFixed(1)}°`);

        setTextSafe("prayerFajr", formatTime12(sunTimes.nauticalDawn));
        setTextSafe("prayerDhuhr", formatTime12(sunTimes.solarNoon));
        setTextSafe("prayerAsr", formatTime12(sunTimes.asrTime));
        setTextSafe("prayerMaghrib", formatTime12(sunTimes.sunset));
        setTextSafe("prayerIsha", formatTime12(sunTimes.astroDusk));
      }

      try {
        const sunNow = getSunPosition(liveTarget, state.lat, state.lon);
        setTextSafe("currentSunAzimuth", `${Number(sunNow.azimuth).toFixed(1)}°`);
        setTextSafe("currentSunAltitude", `${Number(sunNow.altitude).toFixed(1)}°`);
      } catch (e) {}

      try {
        const moonTimes = getMoonTimes(d, state.lat, state.lon);
        const moonIllum = getMoonIllumination(liveTarget);
        const moonAlt = getMoonPosition(liveTarget, state.lat, state.lon);

        setTextSafe("moonriseTime", formatTime12(moonTimes.rise));
        setTextSafe("moonsetTime", formatTime12(moonTimes.set));
        setTextSafe("moonPhaseName", getMoonPhaseKurdishName(moonIllum.phase));
        setTextSafe("moonIllumination", `${Math.round(moonIllum.fraction * 100)}%`);
        setTextSafe("moonCurrentAlt", `${Number(moonAlt).toFixed(1)}°`);
        const iconWrap = document.getElementById("moonIconWrap");
        if (iconWrap) iconWrap.innerHTML = renderMoonSVG("crescent", 34);
      } catch (e) {}

      try {
        const phases = getUpcomingMoonPhases(d);
        const grid = document.getElementById("moonPhasesGrid");
        if (grid) {
          grid.innerHTML = phases.map(p => `
            <div class="phase-item">
              <div class="phase-text">
                <div class="phase-name">${p.name}</div>
                <div class="phase-date">${formatShortDate(p.date)}</div>
              </div>
              ${renderMoonSVG(p.type, 34)}
            </div>
          `).join("");
        }
      } catch (e) {}

      try {
        const gc = getGalacticCenterTimes(d, state.lat, state.lon);
        setTextSafe("gcRise", formatTime12(gc.rise));
        setTextSafe("gcSet", formatTime12(gc.set));
      } catch (e) {}
    }

    function updateLiveClock() {
      const now = new Date();
      let h = now.getHours();
      const m = String(now.getMinutes()).padStart(2, "0");
      const s = String(now.getSeconds()).padStart(2, "0");
      const ampm = h >= 12 ? "pm" : "am";
      let h12 = h % 12;
      if (h12 === 0) h12 = 12;

      document.getElementById("liveClock").textContent =
        `${String(h12).padStart(2, "0")}:${m}:${s} ${ampm}`;
      document.getElementById("bottomTimeCard").textContent =
        `لە کاتی ${String(h).padStart(2, "0")}:${m}`;
    }

    // =========================================================================
    // 6. Auto-GPS & Reverse City Detection
    // =========================================================================
    function findNearestOfflineCity(lat, lon) {
      let best = null;
      let minDist = Infinity;
      for (const c of CITIES_DB) {
        const dLat = c.lat - lat;
        const dLon = c.lon - lon;
        const dist = Math.sqrt(dLat * dLat + dLon * dLon);
        if (dist < minDist) {
          minDist = dist;
          best = c;
        }
      }
      if (best && minDist < 0.65) {
        return best.name;
      }
      return `شوێنی GPS (${lat.toFixed(2)}°, ${lon.toFixed(2)}°)`;
    }

    async function resolveCityNameOnline(lat, lon, fallbackName) {
      try {
        const controller = new AbortController();
        const tid = setTimeout(() => controller.abort(), 3500);
        const res = await fetch(
          `https://nominatim.openstreetmap.org/reverse?format=jsonv2&lat=${lat}&lon=${lon}&accept-language=ckb,ku,ar,en`,
          { signal: controller.signal }
        );
        clearTimeout(tid);
        if (!res.ok) return fallbackName;
        const data = await res.json();
        const addr = data.address || {};
        return addr.city || addr.town || addr.village || addr.county || addr.state || fallbackName;
      } catch (e) {
        return fallbackName;
      }
    }

    async function handlePositionSuccess(pos) {
      const lat = pos.coords.latitude;
      const lon = pos.coords.longitude;
      state.lat = lat;
      state.lon = lon;

      const indicator = document.getElementById("gpsIndicator");
      indicator.classList.remove("searching");
      indicator.classList.add("active");

      const offlineName = findNearestOfflineCity(lat, lon);
      state.cityName = offlineName;
      document.getElementById("statusBadge").textContent = "ئامادەیە (GPS)";
      document.getElementById("gpsNotice").textContent =
        `شوێنەکەت بە شێوەی ئۆتۆماتیکی بە GPS نوێکرایەوە (${offlineName}).`;

      updateAllUI();

      if (navigator.onLine) {
        const preciseName = await resolveCityNameOnline(lat, lon, offlineName);
        if (preciseName && preciseName !== state.cityName) {
          state.cityName = preciseName;
          document.getElementById("gpsNotice").textContent =
            `شوێنەکەت بە شێوەی ئۆتۆماتیکی بە GPS نوێکرایەوە (${preciseName}).`;
          updateAllUI();
        }
      }
    }

    function handlePositionError(err) {
      const indicator = document.getElementById("gpsIndicator");
      indicator.classList.remove("searching", "active");
      document.getElementById("statusBadge").textContent = "ئامادەیە";

      if (window.location.protocol === "content:") {
        document.getElementById("gpsNotice").textContent =
          "تێبینی: بۆ کارکردنی GPSـی خۆکار، فایلەکە لە وێبگەڕی Chrome بکەرەوە یان ناوی شار لە خوارەوە بنووسە.";
      } else {
        document.getElementById("gpsNotice").textContent =
          "مۆڵەتی GPS چالاک نەکراوە؛ شوێنی بنەڕەتی بەکاردەهێنرێت. دەتوانیت مۆڵەتی شوێن بدەیت یان شار هەڵبژێریت.";
      }
    }

    function startAutoGPS() {
      if (!("geolocation" in navigator)) {
        handlePositionError();
        return;
      }

      const indicator = document.getElementById("gpsIndicator");
      indicator.classList.add("searching");
      document.getElementById("statusBadge").textContent = "گەڕان بۆ GPS...";

      navigator.geolocation.getCurrentPosition(
        handlePositionSuccess,
        handlePositionError,
        { enableHighAccuracy: true, timeout: 10000, maximumAge: 0 }
      );

      if (state.watchId !== null) {
        navigator.geolocation.clearWatch(state.watchId);
      }
      state.watchId = navigator.geolocation.watchPosition(
        (pos) => {
          const dLat = Math.abs(pos.coords.latitude - state.lat);
          const dLon = Math.abs(pos.coords.longitude - state.lon);
          if (dLat > 0.005 || dLon > 0.005) {
            handlePositionSuccess(pos);
          }
        },
        () => {},
        { enableHighAccuracy: true, maximumAge: 15000 }
      );
    }

    // =========================================================================
    // 7. Search & Events
    // =========================================================================
    async function searchCity() {
      const q = document.getElementById("citySearchInput").value.trim();
      if (!q) return;

      const lower = q.toLowerCase();
      const found = CITIES_DB.find(c =>
        c.name.includes(q) || c.aliases.some(a => a.includes(lower))
      );

      if (found) {
        state.lat = found.lat;
        state.lon = found.lon;
        state.cityName = found.name;
        document.getElementById("statusBadge").textContent = "ئامادەیە";
        document.getElementById("gpsNotice").textContent =
          `شوێن گۆڕدرا بۆ ${found.name}. بۆ گەڕانەوە بۆ GPS کلیک لە نیشانەی شوێن بکە.`;
        updateAllUI();
        return;
      }

      if (navigator.onLine) {
        document.getElementById("statusBadge").textContent = "گەڕان...";
        try {
          const res = await fetch(
            `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(q)}&limit=1&accept-language=ckb,ku,ar,en`
          );
          const arr = await res.json();
          if (arr && arr.length > 0) {
            state.lat = parseFloat(arr[0].lat);
            state.lon = parseFloat(arr[0].lon);
            state.cityName = q;
            document.getElementById("statusBadge").textContent = "ئامادەیە";
            updateAllUI();
            return;
          }
        } catch (e) {}
      }

      document.getElementById("statusBadge").textContent = "نەدۆزرایەوە";
    }

    document.getElementById("dateInput").addEventListener("change", (e) => {
      if (!e.target.value) return;
      const parts = e.target.value.split("-").map(Number);
      state.selectedDate = new Date(parts[0], parts[1] - 1, parts[2]);
      updateAllUI();
    });

    document.getElementById("todayBtn").addEventListener("click", () => {
      const now = new Date();
      state.selectedDate = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      updateAllUI();
    });

    document.getElementById("calendarQuickBtn").addEventListener("click", () => {
      const inp = document.getElementById("dateInput");
      if (inp.showPicker) inp.showPicker();
      else inp.focus();
    });

    document.getElementById("locateNowBtn").addEventListener("click", startAutoGPS);
    document.getElementById("headerGpsBtn").addEventListener("click", startAutoGPS);

    document.getElementById("searchBtn").addEventListener("click", searchCity);
    document.getElementById("citySearchInput").addEventListener("keydown", (e) => {
      if (e.key === "Enter") searchCity();
    });

    document.getElementById("toggleSunMore").addEventListener("click", function () {
      const extra = document.getElementById("sunExtraRows");
      extra.classList.toggle("open");
      this.classList.toggle("rotated");
    });

    const modal = document.getElementById("citiesModal");
    document.getElementById("menuBtn").addEventListener("click", () => modal.classList.add("open"));
    document.getElementById("closeModalBtn").addEventListener("click", () => modal.classList.remove("open"));
    modal.addEventListener("click", (e) => {
      if (e.target === modal) modal.classList.remove("open");
    });

    const quickList = document.getElementById("quickCitiesList");
    CITIES_DB.forEach(city => {
      const btn = document.createElement("button");
      btn.className = "city-chip";
      btn.textContent = city.name;
      btn.addEventListener("click", () => {
        state.lat = city.lat;
        state.lon = city.lon;
        state.cityName = city.name;
        modal.classList.remove("open");
        updateAllUI();
      });
      quickList.appendChild(btn);
    });

    document.addEventListener("visibilitychange", () => {
      if (!document.hidden) {
        startAutoGPS();
      }
    });

    // =========================================================================
    // 8. Initialize (iOS Safari / WebView Safe)
    // =========================================================================
    function safeRunAll() {
      try { updateAllUI(); } catch (e) {}
      try { updateLiveClock(); } catch (e) {}
    }

    safeRunAll();
    document.addEventListener("DOMContentLoaded", safeRunAll);
    window.addEventListener("load", safeRunAll);

    setInterval(() => {
      try { updateLiveClock(); } catch (e) {}
      try {
        const d = state.selectedDate;
        const now = new Date();
        const liveTarget = new Date(
          d.getFullYear(), d.getMonth(), d.getDate(),
          now.getHours(), now.getMinutes(), now.getSeconds()
        );
        const sunNow = getSunPosition(liveTarget, state.lat, state.lon);
        const azEl = document.getElementById("currentSunAzimuth");
        const altEl = document.getElementById("currentSunAltitude");
        if (azEl) azEl.textContent = `${sunNow.azimuth.toFixed(1)}°`;
        if (altEl) altEl.textContent = `${sunNow.altitude.toFixed(1)}°`;

        const sunTimes = getSunTimesForDate(d, state.lat, state.lon);
        if (sunTimes.sunset && !isNaN(sunTimes.sunset.getTime())) {
          const nowMins = now.getHours() * 60 + now.getMinutes() + now.getSeconds() / 60;
          const sunsetMins = sunTimes.sunset.getHours() * 60 + sunTimes.sunset.getMinutes();
          const afterSunset = nowMins >= sunsetMins;
          const hijriText = getKurdishHijri(d, afterSunset);
          const hijriEl = document.getElementById("headerHijriDate");
          if (hijriEl && hijriEl.textContent !== hijriText) {
            hijriEl.textContent = hijriText;
          }
        }
      } catch (e) {}
    }, 1000);

    try { startAutoGPS(); } catch (e) {}
  </script>
</body>
</html>
