<script setup>
import { ref } from 'vue'

const props = defineProps({
   card: Object
})

const emit = defineEmits([
   'view-detail',
   'delete'
])

const viewDetail = () => {
    emit('view-detail', props.card)
}

const deleteCard = () => {
    emit('delete', props.card?.id)
}
</script>

<template>
  <BasedCard>
    <div class="modern-card">
      <div class="image-wrapper">
        <img
          :src="props.card?.image || 'https://placeholder.com'"
          alt="Student Image"
          class="https://miro.medium.com/1*oZqGznbYXJfBlvGp5gQlYQ.jpeg"
        />
      </div>

      <div class="card-info">
        <h3 class="student-name">{{ props.card?.name || 'Card one' }}</h3>
        <span class="major-badge">{{ props.card?.major || 'Web Developer' }}</span>
        <div class="score-tag">Score: {{ props.card?.score || 0 }}</div>
      </div>

      <div class="button-container">
        <button @click="viewDetail" class="btn btn-primary">
          View Detail
        </button>

        <button @click="deleteCard" class="btn btn-danger">
          Delete
        </button>
      </div>
    </div>
  </BasedCard>
</template>

<style scoped>
.modern-card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 24px;
  width: 260px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.modern-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

.image-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 16px;
}

.profile-img {
  width: 110px;
  height: 110px;
  object-fit: cover;
  border-radius: 50%; 
  border: 3px solid #42b883; 
}

.card-info {
  margin-bottom: 20px;
}

.student-name {
  color: #1a202c;
  font-size: 1.2rem;
  font-weight: 600;
  margin: 0 0 6px 0;
}

.major-badge {
  display: inline-block;
  background-color: #f0fdf4;
  color: #166534;
  font-size: 0.75rem;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 9999px; 
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 8px;
}

.score-tag {
  font-size: 0.85rem;
  color: #718096;
}


.button-container {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.btn {
  padding: 8px 14px;
  font-size: 0.85rem;
  font-weight: 500;
  border-radius: 8px;

}

/* Primary "View Detail" Button (Vue Theme) */
.btn-primary {
  background-color: #42b883;
  color: white;
}

.btn-primary:hover {
  background-color: #33a06f;
}

/* Danger "Delete" Button */
.btn-danger {
  background-color: #fee2e2;
  color: #dc2626;
}

.btn-danger:hover {
  background-color: #fca5a5;
}
</style>


