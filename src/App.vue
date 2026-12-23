<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>
<template>
  <div class="website">

    <!-- เมนูด้านบน -->
    <nav class="navbar">
      <div class="logo">NAN <span>TRAVEL</span></div>
      <div class="menu">
        <a href="#home">หน้าgregแรก</a>
        <a href="#places">สถานที่ท่องเที่ยว</a>
        <a href="#about">ผู้จัดทำ</a>
      </div>
    </nav>

    <!-- ภาพหน้าปก -->
    <section class="hero" id="home">
      <div class="hero-content">
        <h1>เที่ยวเมืองน่าน</h1>
        <h2>สัมผัสธรรมชาติ สูดอากาศบริสุทธิ์</h2>
        <p>ค้นพบเสน่ห์ของเมืองน่าน เมืองเล็ก ๆ ที่เต็มไปด้วยความงดงาม</p>
        <a href="#places" class="hero-btn">ค้นหาสถานที่ท่องเที่ยว</a>
      </div>
    </section>

    <!-- แนะนำ -->
    <section class="intro">
      <h2>ยินดีต้อนรับสู่จังหวัดน่าน</h2>
      <p>
        จังหวัดน่านเป็นเมืองแห่งธรรมชาติและวัฒนธรรม
        มีภูเขาสวยงาม วัดเก่าแก่ และวิถีชีวิตที่เรียบง่าย
        เหมาะสำหรับผู้ที่ต้องการพักผ่อนและสัมผัสธรรมชาติ
      </p>
    </section>

    <!-- สถานที่ท่องเที่ยว -->
    <section class="places" id="places">
      <h2>สถานที่ท่องเที่ยวยอดนิยม</h2>
      <p class="subtitle">7 จุดเช็กอินที่ไม่ควรพลาดในจังหวัดน่าน</p>

      <div class="card-container">

        <div class="card">
          <img src="https://images.unsplash.com/photo-1548013146-72479768bada?w=800" alt="วัดภูมินทร์">
          <div class="card-content">
            <h3>วัดภูมินทร์</h3>
            <p>ชมสถาปัตยกรรมเก่าแก่และภาพจิตรกรรมฝาผนังปู่ม่านย่าม่านอันโด่งดัง</p>
          </div>
        </div>

        <div class="card">
          <img src="https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=800" alt="วัดก๋ง">
          <div class="card-content">
            <h3>วัดก๋ง</h3>
            <p>สัมผัสบรรยากาศวัดและความงดงามของศิลปวัฒนธรรมท้องถิ่น</p>
          </div>
        </div>

        <div class="card">
          <img src="https://images.unsplash.com/photo-1472396961693-142e6e269027?w=800" alt="บ่อเกลือโบราณ">
          <div class="card-content">
            <h3>บ่อเกลือโบราณ</h3>
            <p>เรียนรู้ภูมิปัญญาการทำเกลือสินเธาว์แบบดั้งเดิมของชาวน่าน</p>
          </div>
        </div>

        <div class="card">
          <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?w=800" alt="ดอยเสมอดาว">
          <div class="card-content">
            <h3>ดอยเสมอดาว</h3>
            <p>ชมทะเลหมอก พระอาทิตย์ขึ้น และท้องฟ้าที่เต็มไปด้วยดวงดาว</p>
          </div>
        </div>

        <div class="card">
          <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=800" alt="ดอยภูคา">
          <div class="card-content">
            <h3>ดอยภูคา</h3>
            <p>สัมผัสภูเขาสูงและธรรมชาติที่สวยงาม พร้อมชมดอกชมพูภูคา</p>
          </div>
        </div>

        <div class="card">
          <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=800" alt="ดอยสกาด">
          <div class="card-content">
            <h3>ดอยสกาด</h3>
            <p>พักผ่อนท่ามกลางขุนเขา ชมสายหมอกและวิถีชีวิตชุมชน</p>
          </div>
        </div>

        <div class="card">
          <img src="https://images.unsplash.com/photo-1448375240586-882707db888b?w=800" alt="หมู่บ้านสะปัน">
          <div class="card-content">
            <h3>หมู่บ้านสะปัน</h3>
            <p>หมู่บ้านกลางหุบเขา ชมทุ่งนา สายหมอก น้ำตกที่สวยงาม</p>
          </div>
        </div>

      </div>
    </section>

    <!-- ผู้จัดทำ -->
    <section class="about" id="about">
      <h2>ผู้จัดทำเว็บไซต์</h2>
      <div class="author">
        <div class="author-icon">🌿</div>
        <h3>ศุภนิดา สารถ้อย</h3>
        <p>เว็บไซต์แนะนำสถานที่ท่องเที่ยวจังหวัดน่าน</p>
      </div>
    </section>

    <!-- ท้ายเว็บไซต์ -->
    <footer>
      <p>© 2026 NAN TRAVEL | เว็บไซต์แนะนำการท่องเที่ยวจังหวัดน่าน</p>
    </footer>

  </div>
  <PlaceCard />
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.website {
  font-family: Arial, sans-serif;
  background: #f7f8f2;
  color: #34483a;
}

/* Navbar */
.navbar {
  background: #234b37;
  color: white;
  padding: 18px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 25px;
  font-weight: bold;
}

.logo span {
  color: #d5c58b;
}

.menu {
  display: flex;
  gap: 25px;
}

.menu a {
  color: white;
  text-decoration: none;
  font-size: 15px;
}

.menu a:hover {
  color: #e6d49c;
}

/* Hero */
.hero {
  height: 480px;
  background:
    linear-gradient(rgba(0,0,0,.35), rgba(0,0,0,.45)),
    url("https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=1600")
    center/cover;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: white;
}

.hero h1 {
  font-size: 60px;
  margin-bottom: 15px;
}

.hero h2 {
  font-size: 25px;
  margin-bottom: 15px;
}

.hero p {
  margin-bottom: 30px;
}

.hero-btn {
  background: #d4bd7d;
  color: #263b2c;
  padding: 13px 25px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
}

/* Intro */
.intro {
  text-align: center;
  padding: 60px 20px;
}

.intro h2 {
  color: #315d43;
  font-size: 30px;
  margin-bottom: 20px;
}

.intro p {
  max-width: 750px;
  margin: auto;
  line-height: 1.9;
}

/* Places */
.places {
  padding: 40px 8% 70px;
  text-align: center;
}

.places h2 {
  font-size: 32px;
  color: #315d43;
}

.subtitle {
  color: #888;
  margin: 12px 0 35px;
}

.card-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  text-align: left;
  box-shadow: 0 5px 18px rgba(0,0,0,.09);
  transition: .3s;
}

.card:hover {
  transform: translateY(-7px);
}

.card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.card-content {
  padding: 20px;
}

.card-content h3 {
  color: #315d43;
  font-size: 21px;
  margin-bottom: 12px;
}

.card-content p {
  font-size: 14px;
  line-height: 1.8;
  color: #666;
}

/* About */
.about {
  background: #e8eee5;
  padding: 55px 20px;
  text-align: center;
}

.about h2 {
  color: #315d43;
  margin-bottom: 25px;
}

.author {
  background: white;
  max-width: 400px;
  margin: auto;
  padding: 30px;
  border-radius: 18px;
}

.author-icon {
  font-size: 50px;
  margin-bottom: 15px;
}

.author h3 {
  color: #315d43;
  margin-bottom: 10px;
}

/* Footer */
footer {
  background: #234b37;
  color: white;
  text-align: center;
  padding: 22px;
  font-size: 14px;
}

/* Responsive */
@media (max-width: 768px) {
  .navbar {
    flex-direction: column;
    gap: 15px;
  }

  .menu {
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .hero h1 {
    font-size: 40px;
  }

  .card-container {
    grid-template-columns: 1fr;
  }
}
</style>
