<template>
  <div class="conversation-container">
    <div v-for="(message, index) in messages" :key="index" 
         :class="['message', message.sender]">
      <div class="avatar">
        <img :src="message.avatar" :alt="message.sender">
      </div>
      <div class="balloon">
        <p v-if="index !== messages.length - 1">{{ message.text }}</p>
        <p v-else class="typing">{{ typedText }}</p>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, onUnmounted } from "vue";

const props = defineProps({
  messages: {
    type: Array,
    default: () => [
      { sender: "left", text: "Hey there! How are you?", avatar: "/placeholder.svg?height=50&width=50" },
      { sender: "right", text: "Hi! I'm doing great, thanks for asking!", avatar: "/placeholder.svg?height=50&width=50" },
      { sender: "left", text: "That's wonderful to hear!", avatar: "/placeholder.svg?height=50&width=50" },
      { sender: "right", text: "How about you? How's your day going?", avatar: "/placeholder.svg?height=50&width=50" }
    ]
  }
});

const typedText = ref("");
let typingInterval;

import { onSlideEnter } from '@slidev/client'

onSlideEnter(() => {
  const lastMessage = props.messages[props.messages.length - 1].text;
  let charIndex = 0;
  typedText.value = '';

  typingInterval = setInterval(() => {
    if (charIndex < lastMessage.length) {
      typedText.value += lastMessage[charIndex];
      charIndex++;
    } else {
      clearInterval(typingInterval);
    }
  }, 50);
});

onUnmounted(() => {
  clearInterval(typingInterval);
});
</script>

<style scoped>
.conversation-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1rem;
  max-width: 600px;
  margin: 0 auto;
}

.message {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
}

.message.right {
  flex-direction: row-reverse;
}

.avatar {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  overflow: hidden;
  flex-shrink: 0;
}

.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.balloon {
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 1rem;
  padding: 0.75rem 1rem;
  max-width: 70%;
}

.message.left .balloon {
  border-top-left-radius: 0;
}

.message.right .balloon {
  border-top-right-radius: 0;
}

.balloon p {
  margin: 0;
  color: #fff;
}

.typing::after {
  content: "|";
  animation: blink 0.7s infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}
</style>