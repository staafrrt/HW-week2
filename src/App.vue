<!-- 使用者可以從登入頁面登入，並轉到後台商品頁面
    使用者若尚未登入，畫面會切換回登入頁
    使用者可以查看產品列表
    使用者可以點擊單一產品，查看詳細資訊 -->

<script setup>
  import { ref, onMounted } from 'vue'
  import axios from 'axios'; // 引入 axios

  const baseUrl = import.meta.env.VITE_API_BASE;
  const apiPath = import.meta.env.VITE_API_PATH;

  const user = ref({
      username:'',
      password:''
  })
  // 切換頁面(產品or登入)
  const loginSuccess = ref(false);
  // 產品列表
  const products = ref([]);
  // 單一產品細節
  const tempProduct = ref(null);

  // 取得產品列表
  const getProducts = async () => {
    try{
      const response = await axios.get(`${baseUrl}/api/${apiPath}/admin/products`);
        products.value = response.data.products;
      
    }catch(error){
      alert(`取得產品列表失敗：${error.response?.data?.message}`);
    }
  }

  // 登入功能
  const login = async () =>{
    
    try{
      const res = await axios.post(`${baseUrl}/admin/signin`,user.value)

      // 解構賦值
      const { token, expired } = res.data; 

      // 寫進 cookie，然後設定到期時間與路徑
      document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;

      // 設定預設Header，透過axios發送的請求都會自動攜帶Token
      axios.defaults.headers.common.Authorization = token;

      // 登入後取得產品列表
      await getProducts();
      
      loginSuccess.value = true;
      // console.log(res);
    }catch(error){
      alert(`登入失敗：${error.response?.data?.message}`);
    }
    
  }

    // 檢查cookie裡的token：驗證通過就直接進產品畫面，沒有token或驗證失敗則留在登入畫面
  const checkLogin = async () => {
    const token = document.cookie
      // 把cookie字串拆成陣列，然後找到hexToken=開頭的項目，再拆成=兩邊，取第二個項目
      .split('; ')
      .find((row) => row.startsWith('hexToken='))
      // ?. 的意思是「前面有找到才繼續執行，如果沒找到就返回undefined」，這樣就不用擔心找不到hexToken=開頭的項目而報錯
      ?.split('=')[1];

    // 如果沒有token，則返回，不往下執行
    if (!token) return;
    
    // 設定預設Header，透過axios發送的請求都會自動攜帶Token
    axios.defaults.headers.common.Authorization = token;
    try {
      // 問 API token 有沒有效
      await axios.post(`${baseUrl}/api/user/check`);
      // 如果token有效，則取得產品列表，過期或無效，則跳到catch
      await getProducts();
      // 設定登入成功
      loginSuccess.value = true;
    } catch (error) {
      console.error(error.response?.data?.message);
    }
  };

  onMounted(() => {
    // 檢查cookie裡的token：驗證通過就直接進產品畫面，沒有token或驗證失敗則留在登入畫面
    checkLogin();
  });

</script>



<template>

  <!-- 產品頁 -->
  <div v-if="loginSuccess" class="container py-5">
    <div class="row g-4">
      <!-- 左邊：產品列表 -->
      <div class="col-lg-7">
        <h2 class="h4 mb-3">產品列表</h2>
        <div class="panel table-responsive">
          <table class="table align-middle mb-0">
            <thead>
              <tr>
                <th>產品名稱</th>
                <th class="text-end">原價</th>
                <th class="text-end">售價</th>
                <th class="text-center">是否啟用</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <template v-if="products && products.length > 0">
                <tr v-for="item in products" v-bind:key="item.id">
                  <td>{{ item.title }}</td>
                  <td class="text-end text-secondary">{{ item.origin_price }}</td>
                  <td class="text-end">{{ item.price }}</td>
                  <td class="text-center">{{ item.is_enabled ? '啟用' : '未啟用' }}</td>
                  <td class="text-end">
                    <button type="button" class="btn btn-sm btn-outline-primary text-nowrap" v-on:click="tempProduct = item">查看細節</button>
                  </td>
                </tr>
              </template>
              <tr v-else>
                <td colspan="5" class="text-center text-secondary py-5">尚無產品資料</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- 右邊：產品細節 -->
      <div class="col-lg-5">
        <h2 class="h4 mb-3">產品細節</h2>
        <div v-if="tempProduct" class="panel">
          <img v-bind:src="tempProduct.imageUrl" class="primary-image" alt="主圖" />
          <h3 class="h5 mt-3">
            {{ tempProduct.title }}
            <span class="badge bg-primary ms-2">{{ tempProduct.category }}</span>
          </h3>
          <p class="mb-3">
            <span class="fs-4 fw-bold">{{ tempProduct.price }} 元</span>
            <del class="text-secondary ms-2">{{ tempProduct.origin_price }} 元</del>
          </p>
          <p class="mb-1">商品描述：{{ tempProduct.description }}</p>
          <p class="mb-3">商品內容：{{ tempProduct.content }}</p>
          <div class="image-grid">
            <img
              v-for="url in tempProduct.imagesUrl"
              v-bind:key="url"
              v-bind:src="url"
              class="images"
              alt="副圖"
            />
          </div>
        </div>
        <p v-else class="panel text-center text-secondary py-5">請選擇一個商品查看</p>
      </div>
    </div>
  </div>

  <!-- 登入頁 -->
  <div v-else class="login-page">
    <div class="login-box panel">
      <h1 class="h3 mb-4 text-center">請先登入</h1>
      <form id="form" @submit.prevent="login">
        <div class="form-floating mb-3">
          <input type="email" v-model="user.username" class="form-control" id="username"
            placeholder="name@example.com" required autofocus>
          <label for="username">Email address</label>
        </div>
        <div class="form-floating mb-4">
          <input type="password" v-model="user.password" class="form-control" id="password"
            placeholder="Password" required>
          <label for="password">Password</label>
        </div>
        <button class="btn btn-lg btn-primary w-100" type="submit">登入</button>
      </form>
    </div>
    <p class="mt-4 mb-0 text-secondary">&copy; 2021~∞ - 六角學院</p>
  </div>

</template>

<style scoped>

</style>