- El modelo de dominio será esencial para comprender y representar las entidades clave de este sistema. Cabe destacar que en la relación cliente-comprobante, consideramos que un cliente genera cero a muchos comprobantes, puesto que si a lo largo del tiempo va haciendo compras, este irá generando múltiples comprobantes. Además se agregaron los insumos, los cuales serán necesarios para confeccionar los productos. También agregamos la relación entre los productos y el comprobante, puesto que lo pasamos por alto, quedando así un modelo de dominio más estructurado. Las relaciones agregadas, como bien se puede observar, son muchos a muchos, puesto que un producto puede aparecer en muchos comprobantes y un comprobante puede tener múltiples productos. Similarmente, en la relación de insumos, sabemos que varios productos pueden utilizar el mismo insumo o un insumo se puede utilizar en la fabricación de varios productos diferentes.

- **Actualización a nuevo modelo:** En este nuevo modelo agregamos "Pyme", ya que habrá múltiples de estas. Cada entidad de pyme tendrá sus propios productos, asumimos que serán únicos y que en el caso de que la pyme no posea productos, esta no pueda existir. 

- El modelo de dominio es el siguiente:

<center><img src=https://github.com/Bastiancito/INF255-GRUPO10-2024-1/assets/129925215/f4b08cc3-3501-4706-9430-1042500037f8 alt="Texto alternativo" width="800"></center>



