<template>
  <div class="relative flex min-h-screen">

    <!-- Sidebar -->
    <div 
      class="bg-cyan-600 text-cyan-100 w-64 space-y-6 px-2 py-4 absolute inset-y-0 left-0 transform -translate-x-full
             md:relative md:translate-x-0 transition duration-200 ease-in-out z-50"
      :class="{'-translate-x-full': !showSidebar, 'translate-x-0': showSidebar }">

      <!-- Logo -->
      <a href="#" class="flex items-center space-x-2 px-4">
        <CubeTransparentIcon class="w-10 h-10" />
        <span class="text-2xl font-extrabold text-white">Dev Builds</span>
      </a>

      <!-- Navigation -->
      <nav class="pb-24">
        <a href="#" class="group flex items-center space-x-2 py-3 px-4 hover:bg-cyan-700 rounded">
          <HomeIcon class="w-6 h-6 group-hover:text-cyan-300" />
          <span class="text-white group-hover:text-cyan-300">Dashboard</span>
        </a>
        <a href="#" class="group flex items-center space-x-2 py-3 px-4 hover:bg-cyan-700 rounded">
          <UsersIcon class="w-6 h-6 group-hover:text-cyan-300" />
          <span class="text-white group-hover:text-cyan-300">Team</span>
        </a>
        <a href="#" class="group flex items-center space-x-2 py-3 px-4 hover:bg-cyan-700 rounded">
          <FolderIcon class="w-6 h-6 group-hover:text-cyan-300" />
          <span class="text-white group-hover:text-cyan-300">Projects</span>
        </a>
        <a href="#" class="group flex items-center space-x-2 py-3 px-4 hover:bg-cyan-700 rounded">
          <CalendarIcon class="w-6 h-6 group-hover:text-cyan-300" />
          <span class="text-white group-hover:text-cyan-300">Calendar</span>
        </a>
        <a href="#" class="group flex items-center space-x-2 py-3 px-4 hover:bg-cyan-700 rounded">
          <DocumentIcon class="w-6 h-6 group-hover:text-cyan-300" />
          <span class="text-white group-hover:text-cyan-300">Documents</span>
        </a>
        <a href="#" class="group flex items-center space-x-2 py-3 px-4 hover:bg-cyan-700 rounded">
          <ChartBarIcon class="w-6 h-6 group-hover:text-cyan-300" />
          <span class="text-white group-hover:text-cyan-300">Reports</span>
        </a>
      </nav>

      <!-- Bottom Profile -->
      <div class="absolute bottom-0 left-0 w-full px-4 py-4 border-t border-cyan-500 bg-cyan-700/20">
        <div class="flex items-center space-x-3">
          <img src="../../public/User.jpg" class="w-10 h-10 rounded-full border-2 border-white" alt="User"/>
          <div class="flex flex-col">
            <span class="font-bold text-white">Dev Builds</span>
            <a href="#" class="text-cyan-300 text-sm hover:underline">View Profile</a>
          </div>
        </div>
      </div>

    </div>

    <!-- Click outside detection area -->
    <div 
      v-if="showSidebar"
      @click="showSidebar = false"
      class="fixed inset-0 md:hidden z-40 pointer-events-auto"
    ></div>

    <!-- Main Content -->
    <div class="flex-1">
      <!-- Header -->
      <div class="bg-white shadow px-2 py-4 flex items-center">
        <!-- Toggle button only on mobile -->
        <button @click="showSidebar = !showSidebar" class="text-cyan-600 font-extrabold md:hidden">
          <Bars3BottomLeftIcon class="w-8 h-8" />
        </button>
        <span class="ml-2 font-bold text-cyan-700">Dashboard</span>
      </div>

      <!-- Content -->
      <div class="p-8 text-cyan-700 font-extrabold">
        Main Content
      </div>
    </div>

  </div>
</template>

<script>
import { ref } from 'vue';
import { 
  CalendarIcon, CubeTransparentIcon, DocumentIcon, FolderIcon, 
  HomeIcon, UsersIcon, ChartBarIcon, Bars3BottomLeftIcon 
} from '@heroicons/vue/24/solid';  

export default {
  name: 'Sidebar',
  components: {
    CalendarIcon,
    CubeTransparentIcon,
    DocumentIcon,
    FolderIcon,
    HomeIcon,
    UsersIcon,
    ChartBarIcon,
    Bars3BottomLeftIcon
  },
  setup() {
    const showSidebar = ref(false);
    return { showSidebar };
  }
};
</script>

<style>
html, body {
  overflow-x: hidden;
}
</style>
