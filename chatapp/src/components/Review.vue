<script setup>
import { ref, onMounted, computed, onUnmounted } from "vue"
import { useRouter, useRoute } from "vue-router"
import socketManager from '../socketManager.js'

const router = useRouter()
const route = useRoute()

const animeId    = route.query.id ?? null
const animeTitle = route.query.title ?? animeId

const socket = socketManager.getInstance()
const reviews = ref([])

const expandedIndex = ref(null)
const selectedRatings = ref({})

onMounted(() => {
  if (!socket || !animeId) return

  //　サーバにアニメIDを送信してレビュー取得を依頼
  socket.emit('getReviews', animeId)

  //　サーバからレビューを受信
  socket.on("giveReviews", (data) => {
    try {
      console.log(data)
      const list = JSON.parse(data)
      list.sort((a, b) => b.evaluation - a.evaluation)//評価高い順にソート
      reviews.value = list
    } catch (e) {
      console.error("レビューのデータが不正です:", data)
      reviews.value = []
    }
  })
})

const evaluateReview = (index) => {
  const rating = selectedRatings.value[index]
  if (!rating || !socket || !socket.connected) return

  const review = reviews.value[index].reviewId

  const payload = JSON.stringify({
    animeId: animeId,
    reviewId: review,
    evaluation: rating
  })

  socket.emit('evaluate_review', payload)

  expandedIndex.value = null
}

onUnmounted(() => {
  if (socket) {
    socket.off("giveReviews")
  }
})

const getStars = (score) => {
  const fullStars = Math.floor(score)
  const halfStar = score % 1 >= 0.5
  const emptyStars = 5 - fullStars - (halfStar ? 1 : 0)
  return "★".repeat(fullStars) + (halfStar ? "☆" : "") + "☆".repeat(emptyStars)
}

const setRating = (index, value) => {
  selectedRatings.value[index] = value
}

const toggleExpand = (index) => {
  expandedIndex.value = expandedIndex.value === index ? null : index
}

const goHome = () => {
  router.push({ name: "home" })
}

const goChat = () => {
  router.push({ name: "chat", query: { id: animeId, title: animeTitle } })
}
</script>

<template>
  <div class="review-container">
    <h1 class="text-h3 font-weight-medium">
      レビュー一覧 <span>（{{ animeTitle }}）</span>
    </h1>

    <div class="review-wrapper">
      <div class="review-list">
        <div v-for="(r, i) in reviews" :key="i" class="review-card" @click="toggleExpand(i)">
          <div class="avatar"></div>
          <div class="review-content">
            <p class="review-text">投稿主：{{ r.userName }}</p>
            <p class="review-stars">{{ getStars(r.evaluation) }}</p>
            <p class="review-score">{{ r.evaluation.toFixed(1) }} / 5</p>

            <div v-if="expandedIndex === i" class="expand-area">
              <p class="review-text">{{ r.content }}</p>
              <div class="star-select">
                <span
                  v-for="n in 5"
                  :key="n"
                  class="select-star"
                  :class="{ selected: selectedRatings[i] >= n }"
                  @click.stop="setRating(i, n)"
                >
                  ★
                </span>
              </div>
              <button class="btn btn-evaluate" @click.stop="evaluateReview(i)">
                このレビューを評価する
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="button-area">
      <button class="btn btn-secondary" @click="goHome">戻る</button>
      <button class="btn btn-primary" @click="goChat">レビューを投稿する</button>
    </div>
  </div>
</template>

<style scoped>
.review-container {
  max-width: 80%;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}
.text-h3 {
  text-align: center;
  font-size: 24px;
  margin-bottom: 20px;
}
.review-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 30px;
}
.review-card {
  display: flex;
  align-items: center;
  background: #fff;
  border-radius: 10px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  border: 1px solid #e6e6e6;
}
.avatar {
  width: 50px;
  height: 50px;
  background-color: #ccc;
  border-radius: 50%;
  margin-right: 16px;
}
.review-content {
  flex: 1;
}
.review-text {
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 6px;
}
.review-stars {
  color: #f39c12;
  font-size: 18px;
  margin-bottom: 4px;
}
.review-score {
  font-size: 14px;
  color: #666;
}
/* 下部ボタン */
.button-area {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin-top: 30px;
}
.btn {
  padding: 12px 20px;
  font-size: 14px;
  font-weight: bold;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
.btn-primary {
  background-color: #007bff;
  color: #fff;
}
.btn-primary:hover {
  background-color: #0056b3;
}
.btn-secondary {
  background-color: #6c757d;
  color: #fff;
}
.btn-secondary:hover {
  background-color: #565e64;
}
.expand-area {
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid #ddd;
}
.star-select {
  display: flex;
  gap: 8px;
  margin: 10px 0;
}
.select-star {
  font-size: 24px;
  cursor: pointer;
  color: #ccc;
  transition: color 0.2s;
}
.select-star.selected {
  color: #f39c12;
}
.btn-evaluate {
  padding: 8px 16px;
  font-size: 14px;
  background-color: #28a745;
  color: white;
  border-radius: 6px;
  border: none;
  cursor: pointer;
}
.btn-evaluate:hover {
  background-color: #218838;
}
/* 
.review-container{max-width:80%;margin:0 auto;padding:20px;font-family:Arial, sans-serif;}
.text-h3{text-align:center;margin-bottom:20px;font-size:24px;}
.review-list{display:flex;flex-direction:column;gap:16px;margin-bottom:30px;}
.review-card{display:flex;align-items:center;border:1px solid #e6e6e6;border-radius:10px;padding:16px;box-shadow:0 2px 8px rgba(0,0,0,.08);}
.avatar{width:50px;height:50px;border-radius:50%;background:#ccc;margin-right:16px}
.review-text{font-weight:500;margin-bottom:6px}
.review-score{color:#555;font-size:14px}
.button-area{display:flex;justify-content:center;gap:16px;margin-top:30px}
.btn{padding:12px 20px;border:none;border-radius:8px;font-weight:bold;cursor:pointer}
.btn-primary{background:#007bff;color:#fff}.btn-primary:hover{background:#0056b3}
.btn-secondary{background:#6c757d;color:#fff}.btn-secondary:hover{background:#565e64}
 */

</style>
