<script setup lang="ts">
import { ref } from 'vue'

interface SocialIcon {
  name: string
  icon: string
}

const email = ref<string>('')
const password = ref<string>('')
const confirmPassword = ref<string>('')
const username = ref<string>('')
const isSignUp = ref<boolean>(false)
const isLoading = ref<boolean>(false)

const socialIcons: SocialIcon[] = [
  { name: 'Google', icon: 'google' },
  { name: 'Facebook', icon: 'facebook' },
  { name: 'Apple', icon: 'apple' },
  { name: 'GitHub', icon: 'github' },
]

async function handleSignIn(): Promise<void> {
  if (!email.value || !password.value) return
  isLoading.value = true
  try {
    console.log('Sign in:', { email: email.value })
  } finally {
    isLoading.value = false
  }
}

async function handleSignUp(): Promise<void> {
  if (!email.value || !password.value) return
  isLoading.value = true
  try {
    console.log('Sign up:', { email: email.value, username: username.value })
  } finally {
    isLoading.value = false
  }
}

function handleSocialLogin(provider: string): void {
  console.log('Social login with:', provider)
}
</script>

<template>
  <main>
    <div class="card-geral">
      <div class="form-panel sign-in-panel" :class="{ hidden: isSignUp }">
        <h1>Sign In</h1>
        <div class="social-buttons">
          <button
            v-for="social in socialIcons"
            :key="social.name"
            class="social-btn"
            :title="social.name"
            @click="handleSocialLogin(social.name)"
          >
            <i :class="`fa-brands fa-${social.icon}`"></i>
          </button>
        </div>
        <p class="divider-text">Sign in With Email &amp; Password</p>
        <div class="inputs">
          <input v-model="email" type="email" placeholder="Enter E-mail" />
          <input v-model="password" type="password" placeholder="Enter Password" />
        </div>
        <a href="#" class="forget-link" @click.prevent>Forget Password?</a>
        <button class="btn-red" :disabled="isLoading" @click="handleSignIn">
          {{ isLoading ? 'ENTRANDO...' : 'SIGN IN' }}
        </button>
      </div>

      <div class="form-panel sign-up-panel" :class="{ visible: isSignUp }">
        <h1>Create Account</h1>
        <div class="social-buttons">
          <button
            v-for="social in socialIcons"
            :key="social.name"
            class="social-btn"
            :title="social.name"
            @click="handleSocialLogin(social.name)"
          >
            <i :class="`fa-brands fa-${social.icon}`"></i>
          </button>
        </div>
        <p class="divider-text">Sign up With Email &amp; Password</p>
        <div class="inputs">
          <input v-model="username" type="text" placeholder="Enter Username" />
          <input v-model="email" type="email" placeholder="Enter E-mail" />
          <input v-model="password" type="password" placeholder="Enter Password" />
          <input v-model="confirmPassword" type="password" placeholder="Confirm Password" />
        </div>
        <button class="btn-red" :disabled="isLoading" @click="handleSignUp">
          {{ isLoading ? 'CRIANDO...' : 'SIGN UP' }}
        </button>
      </div>

      <div class="red-panel" :class="{ 'move-left': isSignUp }">
        <template v-if="!isSignUp">
          <h2>Hello World</h2>
          <p>Sign up now and enjoy our site</p>
          <button class="btn-outline" @click="isSignUp = true">SIGN UP</button>
        </template>
        <template v-else>
          <h2>Welcome Back!</h2>
          <p>Already have an account? Sign in now</p>
          <button class="btn-outline" @click="isSignUp = false">SIGN IN</button>
        </template>
      </div>
    </div>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

main {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: var(--white);
}

.card-geral {
  position: relative;
  width: 680px;
  min-height: 480px;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.12);
  background: var(--white);
}

.form-panel {
  position: absolute;
  top: 0;
  width: 54%;
  height: 100%;
  background: var(--white);
  padding: 2.5rem 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
  transition:
    opacity 0.35s ease,
    transform 0.35s ease;
}


.sign-in-panel {
  left: 0;
  opacity: 1;
  transform: translateX(0);
  pointer-events: all;
  z-index: 1;
}

.sign-in-panel.hidden {
  opacity: 0;
  transform: translateX(-30px);
  pointer-events: none;
}

.sign-up-panel {
  right: 0;
  opacity: 0;
  transform: translateX(30px);
  pointer-events: none;
  z-index: 1;
}

.sign-up-panel.visible {
  opacity: 1;
  transform: translateX(0);
  pointer-events: all;
  transition-delay: 0.2s;
}

.red-panel {
  position: absolute;
  top: 0;
  right: 0;
  width: 46%;
  height: 100%;
  background: var(--secundary-card);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
  padding: 2rem;
  z-index: 10;
  border-radius: 0 16px 16px 0;
  transition:
    transform 0.55s cubic-bezier(0.77, 0, 0.18, 1),
    border-radius 0.55s ease;
}

.red-panel::before {
  content: '';
  position: absolute;
  left: -14px;
  top: 50%;
  transform: translateY(-50%);
  border-top: 12px solid transparent;
  border-bottom: 12px solid transparent;
  border-right: 14px solid var(--secundary-card);
  transition: opacity 0.2s ease;
}

.red-panel.move-left {
  transform: translateX(-117.4%);
  border-radius: 16px 0 0 16px;
}

.red-panel.move-left::before {
  opacity: 0;
}

/* ── Tipografia ── */
.form-panel h1 {
  font-size: 24px;
  font-weight: 600;
  color: #111;
}

.red-panel h2 {
  font-size: 26px;
  font-weight: 600;
  color: #fff;
  text-align: center;
}

.red-panel p {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.85);
  text-align: center;
}

.social-buttons {
  display: flex;
  gap: 10px;
}

.social-btn {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  border: 1px solid #ddd;
  background: #fff;
  cursor: pointer;
  font-size: 15px;
  color: #444;
  transition: background 0.15s;
}
.social-btn:hover {
  background: #f5f5f5;
}

.divider-text {
  font-size: 12px;
  color: #888;
}

.inputs {
  display: flex;
  flex-direction: column;
  gap: 8px;
  width: 100%;
}

.inputs input {
  padding: 10px 14px;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
  background: #f5f5f5;
  font-size: 13px;
  outline: none;
  width: 100%;
  transition: border-color 0.15s;
}
.inputs input:focus {
  border-color: var(--secundary-card);
}

.forget-link {
  font-size: 12px;
  color: #666;
  text-decoration: none;
}
.forget-link:hover {
  color: var(--secundary-card);
}


.btn-red {
  background: var(--secundary-card);
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 11px 0;
  width: 100%;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.06em;
  cursor: pointer;
  transition: background 0.15s;
}
.btn-red:hover:not(:disabled) {
  background: var(--secundary-card);
}
.btn-red:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-outline {
  background: transparent;
  color: #fff;
  border: 2px solid #fff;
  border-radius: 8px;
  padding: 10px 28px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.08em;
  cursor: pointer;
  transition: background 0.15s;
}
.btn-outline:hover {
  background: rgba(255, 255, 255, 0.12);
}

.social-btn i {
  font-size: 18px;
}

.social-btn:hover {
  color: #e23333;
}

.social-btn:hover .fa-google {
  color: #db4437;
}
.social-btn:hover .fa-facebook {
  color: #1877f2;
}
.social-btn:hover .fa-apple {
  color: #000;
}
.social-btn:hover .fa-github {
  color: #333;
}
</style>
