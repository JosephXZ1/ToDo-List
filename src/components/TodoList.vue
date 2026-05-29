<script lang="ts" setup>
import { ref, onMounted, computed } from 'vue'
import type { Ref } from 'vue'
import ListItem from './ListItem.vue'

//Definir la estructura de datos usando TypeScript
type Item =
{
    title: string,
    checked?: boolean
}

//Variable reactiva que almacena los datos reales
const storageItems: Ref<Item[]> = ref([])

//Funciones para comunicarse con la memoria del navegador (localStorage)
const setToStorage = (items: Item[]): void =>
{
    localStorage.setItem('list-items', JSON.stringify(items))
}

const getFromStorage = (): Item[] | [] =>
{
    const stored = localStorage.getItem('list-items')
    if (stored)
    {
        return JSON.parse(stored)
    }
    return []
}

//Lista inicial por defecto en caso de que sea la primera vez que se visita la app
const initListItems = (): void =>
{
    if (storageItems.value?.length === 0)
    {
        const listItems =
        [
            { title: 'Hacer lo del profe Agustin', checked: true },
            { title: 'Hacer lo de Carrillo', checked: false },
            { title: 'Jugar PVZ Gardwn Warfare 2', checked: false },
            { title: 'Estudiar Vue', checked: false },
            { title: 'Convertir mi pagina "Como jugar Umamusume" de HTML/CSS/JS Vanilla a Vue', checked: false },
            { title: 'Jugar Red Dead Redemption 2', checked: false },
            { title: 'Jugar Doom', checked: false },
            { title: 'Salir a caminar', checked: false },
            { title: 'Si es fin de semana, salir en familia', checked: false }
        ]
        setToStorage(listItems)
        storageItems.value = listItems
    }
}

//Función que lee la memoria local al iniciar
onMounted(() =>
{
    storageItems.value = getFromStorage()
    initListItems()
})

//Computed que se encarga de reordenar poniendo los completados al final
const sortedList = computed(() =>[...storageItems.value].sort((a, b) => (a.checked ? 1 : 0) - (b.checked ? 1 : 0)))

//Funciones para actualizar el estado del checkbox
const toggleItemChecked = (item: Item): void =>
{
    item.checked = !item.checked
}

const findItemInList = (item: Item): Item | undefined =>
{
    return storageItems.value.find(
        (itemInList: Item) => itemInList.title === item.title
    )
}

const updateItem = (item: Item): void =>
{
    const updatedItem = findItemInList(item)
    if (updatedItem)
    {
        toggleItemChecked(updatedItem)
        setToStorage(storageItems.value)
    }
}
</script>

<template>
    <ul>
        <li :key="key" v-for="(item, key) in sortedList">
        <ListItem :is-checked="item.checked" @click.prevent="updateItem(item)">
            {{ item.title }}
        </ListItem>
        </li>
    </ul>
</template>

<style scoped>
ul {list-style: none;}

li {margin: 0.4rem 0;}
</style>