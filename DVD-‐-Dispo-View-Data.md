# Datatable simples

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/66e252dc-9645-4801-a300-233dc5b7b97a)

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/b2436c7b-0a70-49a0-acf8-f25c0b9ae8b8)

```javascript
import React, { useState } from "react";

import ContentPage from "../layouts/content/ContentPage";
import Datatable from "../components/structured/datatable/Datatable";
import useFetch from "../hooks/useFetchApi";
import ButtonGroup from "../components/ui/buttons/group/ButtonGroup";
import { ENDPOINTS } from "../utils/constants/endpoints";
import { QueryDataButton } from "../components/ui/buttons/icons/IconButton";

function Teste() {
  const [selectedProducts, setSelectedProducts] = useState(null);
  const { data, loading } = useFetch(ENDPOINTS.products.getAll);

  const columns = [
    { field: "name", header: "Nome", minWidth: "350px" },
    { field: "purchasePrice", header: "Preço de compra" },
    { field: "salePrice", header: "Preço de venda" },
    { field: "category", header: "Categoria" },
    { field: "unitOfMeasurement", header: "Unidade de Peso" },
  ];

  const customButtons = (row) => {
    return (
      <ButtonGroup>
        <QueryDataButton
          onClick={() => {
            alert(row.id);
          }}
        />
      </ButtonGroup>
    );
  };
  
  const deleteTest = (row) => {
    alert("Deletando: " + row.id);
  };

  const viewTest = (row) => {
    alert("Vendo: " + row.id);
  };

  return (
    <ContentPage title="Datatable teste">
      <Datatable
        noDataMessage="Produtos não encontrados"
        showCheckbox
        rowsPerPage={[5, 10, 25]}
        columns={columns}
        data={data}
        loading={loading}
        //customButtons={customButtons}
        setSelectedProducts={setSelectedProducts}
        selectedProducts={selectedProducts}
        onDeleteButton={deleteTest}
        onViewButton={viewTest}
      />
    </ContentPage>
  );
}
```