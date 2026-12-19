<template>
  <v-app id="inspire">

    <v-navigation-drawer v-model="drawer">
      <v-sheet class="pa-4 text-center" color="grey-lighten-4">
        <v-avatar class="mb-4" color="#0e2046" size="64">
          <v-img height="30" aspect-ratio="1"
            src="http://empaquesnova.com.mx/wp-content/uploads/2021/12/logofooterova.png">
          </v-img>
        </v-avatar>

        <div><strong>Empaques Nova</strong></div>
      </v-sheet>

      <v-divider></v-divider>

      <v-list>
        <v-list-item v-for="[icon, text] in links" :key="icon" :prepend-icon="icon" :title="text" link></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-main>
      <v-container class="py-8 px-6" fluid>
        <v-row>
          <v-col cols="12">

            <v-data-table :headers="headers" :items="desserts" :sort-by="[{ key: 'calories', order: 'asc' }]">
              <template v-slot:top>
                <v-toolbar flat color="white">
                  <v-toolbar-title>
                    <span class="text-h5">
                      Pedidos Empaques Nova
                    </span>
                  </v-toolbar-title>
                  <v-divider class="mx-4" inset vertical></v-divider>
                  <v-spacer></v-spacer>
                  <v-btn class="mb-2" color="green" dark v-bind="props" @click="dialog = true">
                    Agregar Pedido
                  </v-btn>
                  <v-dialog v-model="dialog" max-width="90%">
                    <v-card>
                      <v-card-title>
                        <span class="text-h5">{{ formTitle }}</span>
                      </v-card-title>

                      <v-card-text>
                        <v-container>
                          <v-row>
                            <v-col cols="12" md="7" sm="7">
                              <v-autocomplete v-model="cliente_id" 
                                label="Elija un Cliente"
                                :items="itemsClientes"
                                item-title="nombre"
                                item-value="id"
                                variant="outlined" 
                                @update:model-value="getDirecciones"></v-autocomplete>
                            </v-col>
                            <v-col cols="12" md="5" sm="5">
                              <v-autocomplete v-model="direccion_id" 
                                label="Elija una dirección"
                                :items="itemsDirecciones"
                                item-title="nombre_corto"
                                item-value="id"
                                variant="outlined"></v-autocomplete>
                            </v-col>
                            <v-col cols="12" md="7" sm="7">
                              <v-autocomplete v-model="producto" label="Elija los Productos"
                                :items="itemsProductos"
                                item-title="descripcion"
                                item-value="id"
                                return-object
                                variant="outlined"></v-autocomplete>
                            </v-col>
                            <v-col cols="12" md="3" sm="3">
                              <v-text-field v-model="cantidad" label="Cantidad" variant="outlined"></v-text-field>
                            </v-col>
                            <v-col cols="12" md="2" sm="2">
                              <v-btn class="mt-4" block color="#0e2046" @click="addProducto">Agregar</v-btn>
                            </v-col>
                            <v-col cols="12" md="12" sm="12">
                              <v-data-table :headers="headerPedido" :items="detallePedido"
                                :sort-by="[{ key: 'calories', order: 'asc' }]">
                                <template v-slot:top>
                                  <v-toolbar flat color="white" class="d-none">
                                  </v-toolbar>
                                </template>
                                <template v-slot:item.actions="{ item }">
                                  <v-icon size="small" @click="deleteItemDetail(item)">
                                    mdi-delete
                                  </v-icon>
                                </template>
                              </v-data-table>
                            </v-col>
                          </v-row>
                        </v-container>
                      </v-card-text>

                      <v-card-actions>
                        <v-spacer></v-spacer>
                        <v-btn color="red" variant="text" @click="closeModalSave">
                          Cancelar
                        </v-btn>
                        <v-btn color="blue-darken-1" variant="text" v-if="pedido_id == 0" @click="save">
                          Guardar
                        </v-btn>
                        <v-btn color="blue-darken-1" variant="text" v-else @click="update">
                          Actualizar
                        </v-btn>
                      </v-card-actions>
                    </v-card>
                  </v-dialog>
                  <v-dialog v-model="dialogDeleteDetail" max-width="500px">
                    <v-card>
                      <v-card-title class="text-h5">Desea eliminar el detalle de pedido?</v-card-title>
                      <v-card-actions>
                        <v-spacer></v-spacer>
                        <v-btn color="red" variant="text" @click="closeDeleteEdit">Cancelar</v-btn>
                        <v-btn color="green" variant="text" @click="deleteDetalleItemConfirm">Confirmar</v-btn>
                        <v-spacer></v-spacer>
                      </v-card-actions>
                    </v-card>
                  </v-dialog>
                  <v-dialog v-model="dialogDelete" max-width="500px">
                    <v-card>
                      <v-card-title class="text-h5">Desea eliminar el pedido completo?</v-card-title>
                      <v-card-actions>
                        <v-spacer></v-spacer>
                        <v-btn color="red" variant="text" @click="closeDelete">Cancel</v-btn>
                        <v-btn color="green" variant="text" @click="deleteItemConfirm">OK</v-btn>
                        <v-spacer></v-spacer>
                      </v-card-actions>
                    </v-card>
                  </v-dialog>
                </v-toolbar>
              </template>
              <template v-slot:item.actions="{ item }">
                <v-icon class="me-2" size="small" @click="editItem(item)">
                  mdi-pencil
                </v-icon>
                <v-icon size="small" @click="deleteItem(item)">
                  mdi-delete
                </v-icon>

                <v-icon size="small" @click="descargaPDF(item)">
                  mdi-file-pdf-box
                </v-icon>

                <v-icon size="small" @click="descargaXML(item)">
                  mdi-file-xml-box
                </v-icon>
              </template>
            </v-data-table>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

const links = [
  ['mdi-cart', 'Pedidos']
]

const drawer = ref(null)
</script>

<script>
import axios from 'axios';
import jsPDF from 'jspdf';
export default {
  data: () => ({
    urlBase: 'http://localhost:8000',
    producto: null,
    cantidad: 0,
    cliente_id: null,
    direccion_id: null,
    itemsProductos: [],
    itemsClientes: [],
    itemsDirecciones: [],
    cards: ['Today', 'Yesterday'],
    drawer: null,
    links: [
      ['mdi-inbox-arrow-down', 'Inbox'],
      ['mdi-send', 'Send'],
      ['mdi-delete', 'Trash'],
      ['mdi-alert-octagon', 'Spam'],
    ],
    dialog: false,
    dialogEdit: false,
    dialogDelete: false,
    dialogDeleteDetail: false,
    headers: [
      { title: 'Id',align: 'start', key: 'id'},
      { title: 'Cliente', key: 'cliente' },
      { title: 'Dirección', key: 'direccion' },
      { title: 'Actions', key: 'actions', sortable: false },
    ],
    desserts: [],
    headerPedido: [
      { title: 'Producto', align: 'start', key: 'producto' },
      { title: 'Cantidad', key: 'cantidad' },
      { title: 'Actions', key: 'actions', sortable: false },
    ],
    detallePedido: [],
    editedIndex: -1,
    editedIndexDetail: -1,
    editedItem: {
      name: '',
      calories: 0,
      fat: 0,
      carbs: 0,
      protein: 0,
    },
    defaultItem: {
      name: '',
      calories: 0,
      fat: 0,
      carbs: 0,
      protein: 0,
    },
    editedItemDetail: {
      idProducto: 0,
      producto: '',
      cantidad: 0
    },
    defaultItemDetail: {
      idProducto: 0,
      producto: '',
      cantidad: 0
    },
    productoEdit: 0,
    cantidadEdit: 0,
    pedido_id: 0,
    detalle_id: 0,
    pedido_completo: []
  }),
  computed: {
    formTitle() {
      return this.editedIndex === -1 ? 'Nuevo Pedido' : 'Editar Pedido'
    },
    formTitleDetail() {
      return 'Editar Detalle de Pedido'
    }
  },

  watch: {
    dialog(val) {
      val || this.close()
    },
    dialogDelete(val) {
      val || this.closeDelete()
    },
  },

  created() {
    this.initialize()
  },

  methods: {

    addProducto() {
      vm.detallePedido.push({'idProducto': vm.producto.id, 'producto': vm.producto.descripcion, 'cantidad': vm.cantidad });
    },

    initialize() {},

    editItem(item) {
      this.editedIndex = this.desserts.indexOf(item)
      this.editedItem = Object.assign({}, item)
      this.dialog = true
      vm.pedido_id = item.id
      vm.cliente_id = item.cliente_id
      vm.getDirecciones()
      vm.getDetallePedido()
      setTimeout(() => {
        vm.direccion_id = item.direccion_id
      }, "1000");
    },
    editItemDetail(item) {
      this.editedIndexDetail = this.detallePedido.indexOf(item)
      this.editedItemDetail = Object.assign({}, item)
      vm.productoEdit = vm.editedItemDetail.producto
      vm.cantidadEdit = vm.editedItemDetail.cantidad
      this.dialogEdit = true
    },

    deleteItem(item) {
      this.editedIndex = this.desserts.indexOf(item)
      this.editedItem = Object.assign({}, item)
      this.dialogDelete = true
      vm.pedido_id = item.id
    },
    deleteItemDetail(item) {
      this.editedIndexDetail = this.detallePedido.indexOf(item)
      this.editedItemDetail = Object.assign({}, item)
      this.dialogDeleteDetail = true
      vm.detalle_id = item.id
    },

    deleteItemConfirm() {
      //this.desserts.splice(this.editedIndex, 1)
      vm.deletePedido()
      vm.getPedidos()
      vm.dialogDelete = false
    },
    deleteDetalleItemConfirm() {
      vm.deleteDetalle()
      vm.getDetallePedido()
      this.closeDeleteEdit()
    },

    closeModalSave(){
      vm.dialog = false
      vm.pedido_id = 0
      vm.cliente_id = null
      vm.direccion_id = null
      vm.productos = []
      vm.producto = null
      vm.cantidad = 0
      vm.detallePedido = []
      vm.getPedidos()
    },
    close() {
      this.dialog = false
      this.$nextTick(() => {
        this.editedItem = Object.assign({}, this.defaultItem)
        this.editedIndex = -1
      })
      
    },
    closeEdit() {
      this.dialogEdit = false
      this.$nextTick(() => {
        this.editedItemDetail = Object.assign({}, this.defaultItemDetail)
        this.editedIndexDetail = -1
      })
    },

    closeDelete() {
      this.dialogDelete = false
      this.$nextTick(() => {
        this.editedItem = Object.assign({}, this.defaultItem)
        this.editedIndex = -1
      })
    },
    closeDeleteEdit() {
      this.dialogDeleteDetail = false
      this.$nextTick(() => {
        this.editedItemDetail = Object.assign({}, this.defaultItemDetail)
        this.editedIndexDetail = -1
      })
    },
    save() {
      axios.get(vm.urlBase +'/savePedido',
      {
        params: {
          cliente_id: vm.cliente_id,
          direccion_id: vm.direccion_id,
          productos: JSON.parse(JSON.stringify(vm.detallePedido))          
        }
      })
      .then(function (response) {
        vm.closeModalSave()
      })
      .catch(function (error) {
        console.log(error);
      })
      
    },
    getClientes() {
      axios.get(vm.urlBase +'/clientes')
      .then(function (response) {
        vm.itemsClientes = response.data
      })
      .catch(function (error) {
        // manejar error
        console.log(error);
      })
    },
    getProductos() {
      axios.get(vm.urlBase +'/productos')
      .then(function (response) {
        vm.itemsProductos = response.data
      })
      .catch(function (error) {
        console.log(error);
      })
    },
    getDirecciones(){
      axios.get(vm.urlBase +'/direcciones',
      {
        params: {
          id: vm.cliente_id
        }
      })
      .then(function (response) {
        vm.itemsDirecciones = response.data
      })
      .catch(function (error) {
        console.log(error);
      })
    },
    getPedidos() {
      axios.get(vm.urlBase +'/pedidos')
      .then(function (response) {
        vm.desserts = response.data
      })
      .catch(function (error) {
        console.log(error);
      })
    },
    getDetallePedido(){
      axios.get(vm.urlBase +'/detallePedido',
      {
        params: {
          pedido_id: vm.pedido_id
        }
      })
      .then(function (response) {
        vm.detallePedido = response.data
      })
      .catch(function (error) {
        console.log(error);
      })
    },
    update() {
      axios.get(vm.urlBase +'/updatePedido',
      {
        params: {
          pedido_id: vm.pedido_id,
          cliente_id: vm.cliente_id,
          direccion_id: vm.direccion_id,
          productos: JSON.parse(JSON.stringify(vm.detallePedido))          
        }
      })
      .then(function (response) {
        vm.closeModalSave()
      })
      .catch(function (error) {
        console.log(error);
      })
      
    },
    deleteDetalle() {
      axios.get(vm.urlBase +'/deleteDetalle',
      {
        params: {
          detalle_id: vm.detalle_id         
        }
      })
      .then(function (response) {
        
      })
      .catch(function (error) {
        console.log(error);
      })
      
    },
    deletePedido() {
      axios.get(vm.urlBase +'/deletePedido',
      {
        params: {
          pedido_id: vm.pedido_id         
        }
      })
      .then(function (response) {
        
      })
      .catch(function (error) {
        console.log(error);
      })
      
    },
    escaparXML(cadena) {
            if (typeof cadena !== 'string') {
                return '';
            };
            cadena = cadena.replace('&', '&amp;')
                .replace('<', '&lt;')
                .replace('>', '&gt;')
                .replace('"', '&quot;');
            return cadena;
    },
    generarXml(datos) {
            var texto = [];
            texto.push('<?xml version="1.0" encoding="UTF-8" ?>\n');
            texto.push('<DRDataTransfer>\n');
            texto.push('<Customer>\n');
            texto.push('\t<Number>');
            texto.push(vm.escaparXML(''+datos.header[0].cliente_id));
            texto.push('</Number>\n');
            texto.push('\t<Name>');
            texto.push(vm.escaparXML(datos.header[0].cliente));
            texto.push('</Name>\n');
            texto.push('<Addresses>\n');
            texto.push('\t<Address Code="'+datos.header[0].direccion_id+'" Description="'+datos.header[0].nombre_corto+'" PostalCode="'+datos.header[0].cp+'" Address1="'+datos.header[0].direccion+'">\n');
            texto.push('</Addresses>\n');
            texto.push('</Customer>\n');
            for(let i = 0; i < datos.detail.length; i++){
              texto.push('<Article>\n');
              texto.push('\t<Number>');
              texto.push(vm.escaparXML(datos.detail[i].sku));
              texto.push('</Number>\n');
              texto.push('\t<Description>');
              texto.push(vm.escaparXML(datos.detail[i].producto));
              texto.push('</Description>\n');
              texto.push('\t<SalesPrice>');
              texto.push(vm.escaparXML(''+datos.detail[i].precio));
              texto.push('</SalesPrice>\n');
              texto.push('</Article>\n');
              texto.push('<Order>\n');
              texto.push('\t<Transaction>');
              texto.push(vm.escaparXML('0'));
              texto.push('</Transaction>\n');
              texto.push('\t<OrderNumber>');
              texto.push(vm.escaparXML(''+datos.detail[i].pedido_id));
              texto.push('</OrderNumber>\n');
              texto.push('\t<PartNumber>');
              texto.push(vm.escaparXML('0'+(i + 1)));
              texto.push('</PartNumber>\n')
              texto.push('\t<OrderedQuantity>');
              texto.push(vm.escaparXML(''+datos.detail[i].cantidad));
              texto.push('</OrderedQuantity>\n')
              texto.push('\t<DueDate>');
              texto.push(vm.escaparXML(''+datos.header[0].fecha_pedido));
              texto.push('</DueDate>\n');
              texto.push('</Order>\n');
            }
            

            texto.push('</DRDataTransfer>\n');
            //No olvidemos especificar el tipo MIME correcto :)
            return new Blob(texto, {
                type: 'application/xml'
            });
    },
    descargarArchivo(contenidoEnBlob, nombreArchivo) {
      var reader = new FileReader();
      reader.onload = function (event) {
      var save = document.createElement('a');
      save.href = event.target.result;
      save.target = '_blank';
      save.download = nombreArchivo || 'archivo.dat';
      var clicEvent = new MouseEvent('click', {
          'view': window,
          'bubbles': true,
          'cancelable': true
      });
      save.dispatchEvent(clicEvent);
      (window.URL || window.webkitURL).revokeObjectURL(save.href);
     };
    reader.readAsDataURL(contenidoEnBlob);
    },
    descargaXML(item){
      vm.getInfoPedidoCompleto(item.id)
      setTimeout(() => {
        vm.descargarArchivo(vm.generarXml(JSON.parse(JSON.stringify(vm.pedido_completo))), 'Pedido_'+item.id+'.xml');
      }, "2000");
    },
    generateData(datos) {
      var result = [];
      var total_piezas = 0;
      var total = 0;
        for (var i = 0; i < datos.detail.length; i++) {
          datos.detail[i].no = (i + 1).toString();
          result.push(Object.assign({}, datos.detail[i]));
          total_piezas += parseInt(datos.detail[i].cantidad);
          total += parseInt(datos.detail[i].precio); 
        }
      datos.header[0].total_piezas = ''+total_piezas;
      datos.header[0].total = ''+total;
      return result;
    },
    generaDocumentoPDF(datos){
      /*var doc = new jsPDF()
      doc.text('Resumen Pedido '+datos.header[0].id, 75, 10)
      doc.save('pedido_'+datos.header[0].id+'.pdf')*/
      //vm.generateData(datos)
      function createHeaders(keys) {
        var result = [];
        for (var i = 0; i < keys.length; i += 1) {
          result.push({
            id: keys[i],
            name: keys[i],
            prompt: keys[i],
            width: 50,
            align: "center",
            padding: 0
          });
        }
        return result;
      }

      var headers = createHeaders([
        "no",
        "sku",
        "producto",
        "precio",
        "cantidad",
      ]);
      
      var doc = new jsPDF({ putOnlyUsedFonts: true, orientation: "portrait" });
      doc.table(10, 43, vm.generateData(datos), headers, { autoSize: false });
      doc.setFontSize(14);
      doc.text('Resumen Pedido '+datos.header[0].id, 75, 10)
      doc.setFontSize(12);
      doc.text('Cliente: '+datos.header[0].cliente, 10, 20)
      doc.text('Dirección: '+datos.header[0].direccion, 75, 20)
      doc.text('Fecha de Pedido: '+datos.header[0].fecha_pedido, 140, 20)
      doc.text('Total Piezas: '+datos.header[0].total_piezas, 10, 30)
      doc.text('Total: $'+datos.header[0].total, 75, 30)
      doc.setFontSize(10);
      doc.text('Detalles del Pedido', 10, 40)
      doc.save('pedido_'+datos.header[0].id+'.pdf')
    },
    descargaPDF(item){
      vm.getInfoPedidoCompleto(item.id)
      setTimeout(() => {
        vm.generaDocumentoPDF(JSON.parse(JSON.stringify(vm.pedido_completo)))
      }, "2000");
    },
    getInfoPedidoCompleto(id){
      axios.get(vm.urlBase +'/infoPedidoCompleto',
      {
        params: {
          pedido_id: id
        }
      })
      .then(function (response) {
        vm.pedido_completo = response.data
      })
      .catch(function (error) {
        console.log(error);
      })
    }
  },
  mounted() {
    window.vm = this
    //vm.getClientes()
    //vm.getProductos()
    //vm.getPedidos()
  }
}
</script>