<script setup>
import {ref} from "vue";

const slideIndex = ref(0);
const reviews = ref([
  {
    text: 'Замечательный сервис! Теперь я знаю, что у меня рак!',
    author: 'Антон Палыч',
    date: '11.22.2025',
    avatar: '/review.jpg',
    rate: '8/10',
  },
  {
    text: 'Замечательный сервис! Теперь я знаю, что у меня рак!',
    author: 'Евгений Палыч',
    date: '11.22.2025',
    avatar: '/review.jpg',
    rate: '8/10',
  },
  {
    text: 'Замечательный сервис! Теперь я знаю, что у меня рак!',
    author: 'Василий',
    date: '11.22.2025',
    avatar: '/review.jpg',
    rate: '8/10',
  },
]);
const nextReview = () => {
  slideIndex.value = (slideIndex.value + 1) % reviews.value.length
}
</script>

<template>
  <header class="header">
    <img src="/logo.png" alt="" class="header__logo">
    <nav>
      <router-link class="header__link" href="">О компании</router-link>
      <router-link class="header__link" href="">Преимущества</router-link>
      <router-link class="header__link" href="">Мои анализы</router-link>
    </nav>
  </header>
  <section class="about">
    <div class="container">
      <img src="@/assets/about.jpg" alt="">
      <div class="about__text">
        <h3>О компании</h3>
        <p>
          Мы создаём современное медицинское пространство, где ваши анализы всегда под рукой
        </p>
      </div>
    </div>
  </section>
  <section class="advantages">
    <h2 class="advantages__title">Наши преимущества</h2>

    <ul>
      <li>
        <details>
          <summary>Удобный доступ</summary>
          <p>Просматривайте и скачивайте результаты анализов в любое время</p>
        </details>
      </li>
      <li>
        <details>
          <summary>Безопасность</summary>
          <p>Ваши данные защищены современными протоколами безопасности</p>
        </details>
      </li>
      <li>
        <details>
          <summary>Поддержка врачей</summary>
          <p>Делитесь результатами напрямую с лечащим врачом</p>
        </details>
      </li>
      <li>
        <details>
          <summary>Скорость и точность</summary>
          <p>Получите детайльные данные о своем организме уже завтра</p>
        </details>
      </li>
      <li>
        <details>
          <summary>Совместимость</summary>
          <p>Интеграция с клиниками и лабораториями для быстрой загрузки данных</p>
        </details>
      </li>
    </ul>
  </section>
  <section class="reviews">
    <transition name="slide" mode="out-in">
      <div class="review__card" :key="slideIndex">
        <div class="flex-center">
          <img :src="reviews[slideIndex].avatar" alt="">
          <p class="review__author">{{reviews[slideIndex].author}}</p>
          <p class="review__rate">{{reviews[slideIndex].rate}}</p>
        </div>
        <p class="review__text">{{reviews[slideIndex].text}}</p>
        <p class="review__date">{{reviews[slideIndex].date}}</p>
      </div>
    </transition>
    <button class="btn btn-primary" @click="nextReview">Следующий</button>
  </section>
  <section class="stats">
    <h2 class="stats__title">Наша статистика</h2>
    <div class="stats__grid">
      <div class="stat">
        <p class="stat__number">98%</p>
        <p class="stat__text">Довольных клиентов</p>
      </div>
      <div class="stat">
        <p class="stat__number">5000+</p>
        <p class="stat__text">Анализов</p>
      </div>
      <div class="stat">
        <p class="stat__number">24/7</p>
        <p class="stat__text">Доступ</p>
      </div>
      <div class="stat">
        <p class="stat__number">0мс</p>
        <p class="stat__text">Отклик сервера</p>
      </div>
      <div class="stat">
        <p class="stat__number">99%</p>
        <p class="stat__text">Маржа</p>
      </div>
    </div>
  </section>
  <footer class="footer">
    <img src="/logo.png" alt="" class="footer__logo">
    <nav>
      <ul class="footer__nav">
        <li><router-link to="">О компании</router-link></li>
        <li><router-link to="">Преимущетсва</router-link></li>
        <li><router-link to="">Мои анализы</router-link></li>
      </ul>
    </nav>
    <p class="footer_phone">8 (800) 111-11-11</p>
  </footer>

</template>

<style scoped>

.slide-enter-active {
  animation: slideIn .3s ease-in-out forwards;
}
.slide-leave-active {
  animation: slideOut 0.3s ease-in-out forwards;
}

@keyframes slideIn {
  0% {opacity: 0; transform: translateX(50%)}
  100% {opacity: 1; transform: translateX(0%)}
}
@keyframes slideOut {
  0% {opacity: 1; transform: translateX(0%)}
  100% {opacity: 0; transform: translateX(-50%)}
}
</style>