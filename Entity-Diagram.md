```mermaid
erDiagram

    PRINTER {
        string name
        int bed_size_x
        int bed_size_y
        int print_height
    }

    FILAMENT_TYPE {
        string name
        string manufacturer
        int extruder_temperature
        int bed_temperature
    }

    FILAMENT {
        string color
        string notes
        FILAMENT_TYPE Type
        float spool_size_grams
        float used_grams
    }

    PRINT_REQUEST {
        USER requester
        PRINTER assigned_printer
        FILAMENT filament
        string request_object
        string notes
    }

    USER {}

    FILAMENT_TYPE ||--|{ FILAMENT : "maps to"


    PRINT_REQUEST ||--o| FILAMENT : "may request one"
    PRINT_REQUEST }|--|{ USER     : "has many"
    PRINT_REQUEST ||--o| PRINTER  : "assigned to"

```