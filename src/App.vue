<script setup lang="ts">
import { onMounted, ref } from 'vue';

onMounted(() => {
  syncFromStorage();
})

const tasksModel = ref<{
  tasks: any[];
  editing: number | null;
}>({
  tasks: [],
  editing: null,
});

const createTask = (_: any, form$: any) => {
  addToStorage(form$.data);
  syncFromStorage();

  form$.reset();
};

const addToStorage = (data: any) => {
  let localData = localStorage.getItem('tasks');
  let storageData = localData ? JSON.parse(localData) : [];

  storageData.push(data);
  localStorage.setItem('tasks', JSON.stringify(storageData));
};

const syncFromStorage = () => {
  let localTasks = localStorage.getItem('tasks');

  tasksModel.value = {
    tasks: localTasks ? JSON.parse(localTasks) : [],
    editing: null,
  };
};

const syncToStorage = () => {
  localStorage.setItem('tasks', JSON.stringify(tasksModel.value.tasks));
};

const edit = (index: number | null) => {
  tasksModel.value.editing = index;
};

const cancel = () => {
  tasksModel.value.editing = null;
  syncFromStorage();
};

const save = () => {
  syncToStorage();
  tasksModel.value.editing = null;
};

</script>

<template>
  <div class="page">
    <div class="container">
      <h1 class="h1">The Task List</h1>

      <Vueform size="lg" :endpoint="createTask">
        <TextElement name="task" placeholder="Add a task" floating="Task Name" rules="required" />
        <RadiogroupElement name="type" :items="['Personal', 'Business']" view="tabs" default="Personal" />
        <ButtonElement name="button" align="right" submits>Create Task</ButtonElement>
      </Vueform>
    </div>
  </div>


</template>

<style lang="scss">
.page {
  background: #f1f5f9;
  width: 100%;
  min-height: 100vh;
  padding-top: 2rem;
}

.container {
  max-width: 600px;
  margin: 0 auto;
}

h1 {
  font-size: 48px;
  margin-bottom: 2rem;
  font-weight: 600;
}

.divider {
  margin: 2rem 0;
  border-color: #e2e8f0;
}

.task-container {
  background: #ffffff;
  padding: 1rem;

  &.is-personal {
    border-left: 3px solid green;
  }

  &.is-business {
    border-left: 3px solid purple;
  }
}

.task-wrapper {
  display: flex;
  align-items: center;
}

.vf-list-handle.task-sort-handle {
  top: 1rem;
}
</style>
