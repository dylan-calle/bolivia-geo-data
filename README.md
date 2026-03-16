# Bolivia Geo Data

A ready-to-use dataset of the administrative divisions of Bolivia, including:

- Departamentos
- Provincias
- Municipios
- Localidades

This repository is intended to help developers quickly integrate Bolivian geographic data into applications, APIs, or databases.

All the information was extracted from:
https://computo.oep.org.bo/

## Administrative hierarchy

Bolivia uses the following administrative structure:

Country
└── Departamento
└── Provincia
└── Municipio
└── Localidad

## Dataset structure

The dataset contains the following entities:

| Table        | Description                     |
| ------------ | ------------------------------- |
| Pais         | Country information             |
| Departamento | Departments of Bolivia          |
| Provincia    | Provinces inside departments    |
| Municipio    | Municipalities inside provinces |
| Localidad    | Local/Towns populated places    |

## Example

Department → Province → Municipality

Cochabamba
└ Quillacollo
└ Quillacollo

## Usage

The dataset can be used for:

- Address forms
- School systems
- Government systems
- Maps and geolocation
- Analytics dashboards

## Formats

- SQL (PostgreSQL / MySQL)
- JSON

## Contributions

Contributions are welcome!

You can help improve this dataset by adding information such as:

- Latitude and longitude
- Languages spoken
- Population
- Codes (INE or other official identifiers)
- Corrections or missing locations

Feel free to open a PR.
