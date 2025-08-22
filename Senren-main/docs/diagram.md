# Diagram

Add-on: [Kanji Colorizer (stroke order diagrams)](https://ankiweb.net/shared/info/1964372878)

## Configure add-on
Go to: Tools -> Add-ons -> Kanji Colorizer stroke order diagrams -> Config 
Your configuration should look like this.
```
{
    "diagrammed-characters": "auto",
    "dst-field": "diagram",
    "grid": "2x2diag",
    "group-mode": false,
    "image-size": 327,
    "mode": "spectrum",
    "model": "Senren",
    "overwrite-dest": false,
    "saturation": 0.95,
    "src-field": "word",
    "value": 0.75
}
```
Most IMPORTANT fields are: dst-field, model, src-field. 
- dst-field: destination field meaning where the diagram will be added.
- model: your notetype's name.
- src-field: source field, where your word at.
The other field you can read add-on instruction to customize by yourself or keep the same as mine. 
