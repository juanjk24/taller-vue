<script setup>
  import ListContacts from './components/list-contacts.vue';
  import SearchContacts from './components/search-contacts.vue';
  import { getAllContacts } from './services/contact-api';
  import { useListaContacs } from './composables/use-list-contacts';

  const { contactList } = useListaContacs()
  const title = 'Lista de contactos'

  const clearList = (newList) => {
    contactList.value = newList
  }

  const filterListContact = (kword) => {
    if (kword.trim() === '') {
      contactList.value = getAllContacts()
    }
    contactList.value = contactList.value.filter(
      (contact) => {
        return contact.name.toLowerCase().includes(kword.toLowerCase())
      }
    )
  }

</script>

<template>
  <div class="flex items-center flex-col p-5">
    <h1 class="text-xl m-4"> {{ title }} </h1>

    <search-contacts @filterContact="filterListContact"/>
    
    <list-contacts title="Lista de Resultados"/>

    <div>
      <button 
        class="bg-blue-500 py-1.5 px-5"
        @click="clearList()"
      >
        Limpiar
      </button>
    </div>
  </div>
</template>