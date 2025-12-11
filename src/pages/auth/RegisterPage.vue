<template>
  <q-layout>
      <q-page-container>
          <q-page>
           <div class="row">
              <div class="col-md-6 fixed-center col-xs-12 text-center">
                  <q-card class="my-card">
                    <q-card-section>
                      <div class="text-h5 text-primary text-center">Registrasi</div>
                      <div class="q-mb-sm text-center">Daftarkan akun anda sekarang</div>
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
                         v-model="namaLengkap"
                          label="Masukan Nama Lengkap"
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
                         v-model="email"
                          label="Masukan Email anda"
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
                         v-model="noTelp"
                          label="Masukan No Anda"
                          outlined
                          dense
                          :rules="[
                            val => val !== '' || 'Mohon isi'
                          ]"
                        >
                         <template v-slot:prepend>
                            <q-icon name="call" color="primary" />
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
                          label="Registrasi"
                          unelevated
                          outline
                          no-caps
                          class="full-width"
                          type="submit"
                          />

                          <q-btn color="primary"
                          label="Login"
                          unelevated
                          no-caps
                          class="full-width q-mt-sm"
                          :to="{
                            name: 'LoginPage'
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
import { ref } from "vue";
import { api } from "src/boot/axios";
import { useQuasar } from "quasar";
import { useRouter } from "vue-router";

  const username = ref('')
  const password = ref('')
  const namaLengkap = ref('')
  const email = ref('')
  const noTelp = ref('')
  const router = useRouter()
  const q = useQuasar()

  const onSubmit = async () => {
    try {
      const res = await api.post('users/register',{
        username:username.value,
        password:password.value,
        nama: namaLengkap.value,
        noTelp: noTelp.value,
        email: email.value
      })
       q.notify({
        type: 'positive',
        message: res.data.message
      })

      router.push({
        name: 'LoginPage'
      })
      console.log(res.data)
    } catch (error)  {
      q.notify({
        type: 'negative',
        message:error.response.data
      })
      console.log(error)
    }
  }

</script>
