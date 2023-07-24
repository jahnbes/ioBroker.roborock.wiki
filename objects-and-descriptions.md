# Objekte und ihre Bedeutung im Adapter iobroker.roborock

Diese Liste soll neuen Nutzern eine Hilfestellung bei der Verwendung des Adapters sein.

Mir ist klar, dass diese Liste nicht vollständig ist, wofür es mehrere Gründe gibt, u.a. nutze ich einen Roborock S7 MaxV ohne Absaug- oder Wischstation. Somit kann ich zu Objekte des Adapters, die damit zusammenhängen, nichts sagen. Ich kann sie nicht mal zweifelsfrei erkennen. Aber vielleicht Ihr.

* ## cleaninginfo.*

  * **clean_area** - Total Area

    | Wert | Bedeutung                         |
    | :---:  | :---                               |
    | n    | Summe der gereinigten Fläche in m²|

  * **clean_count** - Cycles

    | Wert | Bedeutung                         |
    | :---:  | :---                               |
    | n    | Gesamtzahl der Reinigungszyklen |

  * **clean_time** - Total Time

    | Wert | Bedeutung                         |
    | :---:  | :---                               |
    | n    | Dauer insgesamt in Stunden |

  * **dust_collection_count** - Times Dust Collectede
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | n    | ? |

* ## cleaninginfo.Records.n

  * **cleaninginfo.Records.n**
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | n    | Nummer des Reinigungsvorganges |

  * **area** - Cleaning Area
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | n    | gereinigte Fläche in m² |

  * **begin** - Start cleaning time
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | ...    | Start (Tag, Uhrzeit) |

  * **clean_type** - Clean Type
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 2    | ? |
    | 3    | ? |

  * **complete** - Completion Type
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 1    | ? |

  * **duration** - Duration cleaning time
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | n    | Reinigungsdauer in Minuten |

  * **end** - End cleaning time
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | ...    | Ende (Tag, Uhrzeit) |

  * **finish_reason** - Clean Finish Reason
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 54    | ? |
    | 56    | ? |

  * **map_flag** - ID of used map
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | n    | Nummer der genutzten Karte, z.B. Etage |

  * **start_type** - Start Type
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 2    | ? |
    | 101    | ? |

  * **wash_count** - Number of washes
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | n    | Anzahl (der Reinigungen in der Waschstation?) |

* ## commands.*

  * **app_charge** - Charge vacuum
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | true    | Andocken an Ladestation, Laden beginnt |

  * **app_pause** - Pause vacuum
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | true    | Pause beginnt |

  * **app_segment_clean** - Start room cleaning
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | true    | Start Einzelzimmerreinigung |

  * **find_me** - Find me
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | true    | suchen, Roboter meldet sich vom aktuellen Standort |

  * **resume_segment_clean** - Resume room cleaning
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | true    | Fortsetzen der Einzelzimmerreinigung |

  * **resume_zoned_clean** - Resume zone cleaning
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | true    | Fortsetzen der Zonenreinigung |

  * **set_carpet_clean_mode** - Carpet Avoidance Mode
    > Teppichvermeidungsmodus
  
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 0    | vermeiden Teppich / avoid |
    | 1    | anheben Wischmopp / rise |
    | 2    | ignorieren Teppich / ignore |

  * **set_custom_mode** - Sunction power
    > Saugstärke
  
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 101    | leise |
    | 102    | normal / balanced |
    | 103    | turbo |
    | 104    | max |
    | 105    | aus / off |
    | 108    | max+ |

  * **set_mop_mode** - Mop Route
    > Wischroute
  
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 300    | normal |
    | 301    | gründlich |
    | 303    | gründlich+ |

  * **set_water_box_custom_mode** - Scrub intensity
    > Wischintensität
  
    | Wert | Bedeutung                         |
    | :---:  | :---:                               |
    | 200    | aus |
    | 201    | normal |
    | 202    | mittel |
    | 203    | intensiv |
