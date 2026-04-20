<template>
    <div>
        <h1>Welcome to Vue Router Demo</h1>
        <p>Explore the navigation bar to see routing in action!</p>
    </div>
</template>

<script setup>
import { isAuthenticated, logout } from '@/apis/auth'
import { useRouter } from 'vue-router'
import { useNavStore } from '@/stores/navStore'

const router = useRouter()
const { updateNavRoutes } = useNavStore()

const handleLogout = () => {
    //remove dynamically added routes if any
    if (router.hasRoute('vipExclusive')) {
        router.removeRoute('vipExclusive')
        updateNavRoutes() //update navigation store to reflect removed routes
    }
    logout()
}
</script>

<style lang="scss" scoped></style>