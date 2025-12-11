<template>
  <q-layout>
      <q-page-container>
          <q-page>
           <div class="row">
              <div class="col-md-6 fixed-center col-xs-12 text-center">
                  <q-card class="my-card">
                    <q-card-section>
                      <div class="text-h5 text-primary text-center">Login</div>
                      <div class="q-mb-sm text-center">Masukan username dan password anda</div>
                      <q-form @submit="onSubmit">
                        <q-input
                         v-model="username"
                          label="Masukan Username"
                          outlined
                          dense
                          :rules="[
                            val => val !== '' || 'Mohon isi'
                          ]"
                        >
                         <template v-slot:prepend>
                            <q-icon name="person" color="primary" />
                          </template>
                        </q-input>

                         <q-input
                         v-model="password"
                          label="Masukan Password"
                          outlined
                          dense
                          type="password"
                          :rules="[
                            val => val !== '' || 'Mohon isi'
                          ]"
                         >
                         <template v-slot:prepend>
                            <q-icon name="lock" color="primary"/>
                          </template>
                         </q-input>
                          <q-btn color="primary"
                          label="Login"
                          type="submit"
                          unelevated
                          no-caps
                          class="full-width"
                          />
                          <q-btn color="primary"
                          label="Registrasi"
                          unelevated
                          outline
                          no-caps
                          class="full-width q-mt-sm"
                          :to="{
                            name: 'RegisterPage'
                          }"
                          />
                      </q-form>
                    </q-card-section>
                  </q-card>
              </div>
            </div>
          </q-page>
      </q-page-container>
  </q-layout>
</template>
<script setup>
import { useQuasar } from "quasar";
import { api } from "src/boot/axios";
import { ref } from "vue";
import { useRouter } from "vue-router";

  const username = ref('')
  const password = ref('')
  const q = useQuasar()
  const router = useRouter()

  const onSubmit = async () => {
    try {
      const res = await api.post('users/login', {
        username: username.value,
        password: password.value
      })
      console.log(res.data)
      q.notify({
        message: res.data.message,
        type: 'positive'
      })

      router.push({
        name: 'dashboardAdmin'
      })
    } catch (error) {
      console.log(error)
      q.notify({
        message: error.response.data,
        type: 'negative'
      })
    }
  }

</script>
