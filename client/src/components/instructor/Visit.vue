<script setup lang="ts">

import {nextTick, ref} from "vue";
import {useRoute} from "vue-router";

const route = useRoute()
const course = route.params.course

const props = defineProps(["visit_info", "read_only"])
const emit = defineEmits(["open", "close"])

const dialogRef = ref<HTMLDialogElement>();
const showing = ref<boolean>(false);

const taNotesBox = ref<HTMLTextAreaElement>();
const taNotesText = ref("");
const errorMessage = ref("");
const visitEnded = ref(false);

const show = () => {
  errorMessage.value = "";
  visitEnded.value = false;
  dialogRef.value?.showModal();
  showing.value = true;
  emit("open")
  nextTick(() => {taNotesBox.value?.focus()})
}

const hide = () => {
  dialogRef.value?.close()
  showing.value = false;
  taNotesText.value = "";
  emit("close")
}

defineExpose({show: show, hide: hide})


function submitVisit(after?: () => void) {
  errorMessage.value = "";
  taNotesBox.value?.reportValidity();

  if (taNotesBox.value?.checkValidity()) {
    fetch(`/api/course/${course}/end-visit`, {
      method: "POST",
      body: JSON.stringify({"id": props?.visit_info["visitID"], "reason": taNotesText.value}),
      headers: {"Content-Type": "application/json"}
    }).then(res => {
      if (res.ok && after) {
        visitEnded.value = true;
        after();
      } else if (res.ok) {
        hide();
      } else {
        errorMessage.value = "Failed to end the visit.";
      }
    }).catch(() => {
      errorMessage.value = "Failed to end the visit.";
    })
  }
}

const sendToBack = () => {
  fetch(`/api/course/${course}/enqueue/ta`, {
    method: "POST",
    body: JSON.stringify({"identifier": props.visit_info["username"]}),
    headers: {"Content-Type": "application/json"}
  }).then(res => {
    if (res.ok) {
      hide();
    } else {
      return res.json().then(json => {
        throw new Error(json["message"]);
      })
    }
  }).catch(e => {
    const reason = e instanceof SyntaxError ? "request failed" : e.message;
    errorMessage.value = `The visit ended, but the student could not be returned to the queue (${reason}). Click End and Return to Back to retry.`;
  })
}

const cancelVisit = () => {
  fetch(`/api/course/${course}/cancel-visit`, {
    method: "POST",
    body: JSON.stringify({"visit_id": props.visit_info["visitID"]}),
    headers: {"Content-Type": "application/json"}
  }).then(res => {
    if (res.ok) {
      hide();
    }
  })
}

const closeBtn = ref();

</script>

<template>
  <dialog @keydown.esc.prevent="" @close="$emit('close')" v-show="showing" ref="dialogRef" id="visit" class="modal">

    <div id="student-info">
      <h2 id="visit-student-name">{{ visit_info["preferred_name"] }}</h2>
      <h3 id="visit-student-email">{{ visit_info["username"] }}@buffalo.edu</h3>
      <br/>
      <label for="student-visit-reason">Visit Reason</label>
      <textarea class="visit-reason-textbox" ref="visitNotes" id="student-visit-reason" disabled>{{ visit_info["visit_reason"] !== null ? visit_info["visit_reason"] : "None provided."}}</textarea>
    </div>

    <div id="visit-controls" v-if="!read_only">
      <label for="ta-visit-notes">Visit Notes</label>
      <textarea ref="taNotesBox" v-model="taNotesText" id="ta-visit-notes" placeholder="How did the visit go?"
                required :disabled="visitEnded"></textarea>
      <button @click="() => submitVisit()" id="end-visit" class="important">End Visit</button>
      <button @click="() => submitVisit(sendToBack)" id="end-visit-return-front">End and Return to Back</button>
      <button @click="cancelVisit" id="end-visit-cancel" :disabled="visitEnded">Cancel Visit</button>
      <p id="visit-error-message" role="alert" v-if="errorMessage">{{ errorMessage }}</p>
    </div>
    <div id="visit-controls" v-else>
      <label for="ta-visit-notes">Visit Notes</label>
      <textarea ref="taNotesBox" id="ta-visit-notes" disabled :value="visit_info['visit_result'] !== null ? visit_info['visit_result'] : 'None provided.'"></textarea>
      <button @click="hide()" id="end-visit-cancel" ref="closeBtn">Close</button>
    </div>


  </dialog>
</template>

<style scoped>
@import "../../assets/css/visit.css";

</style>