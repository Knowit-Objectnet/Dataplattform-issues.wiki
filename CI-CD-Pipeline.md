# CI/CD Pipeline

Dette er noen skisser som beskriver en tenkt CI/CD pipeline. Planen er at dev og prod miljøene skal deles opp i to forskjellige AWS kontoer, slik at de ikke påvirker hverandre eller bruker hverandres ressurser. Hver AWS konto skal ha to miljøer hver (e.g. pre-prod og prod) hvor E2E testing kjøres på det første miljøet (e.g. pre-prod), som deretter blir deployet til det andre miljøet (e.g. prod) dersom testene ikke feiler.

![CICD pipeline 1](https://drive.google.com/file/d/1jBROyIi3a_Z9oUJQcTqmHrHcrgrhtqZK/view?usp=sharing)

![CDCD pipeline 2](https://drive.google.com/file/d/1MztWl9kEqkFWCz7kKjwQ--8xj34Jz-RQ/view?usp=sharing)