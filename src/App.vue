<template>
  <div>
    <button @click="startCamera">Allow Front Camera</button>
    <video ref="video" autoplay playsinline></video>
  </div>
</template>

<script>
export default {
  name: "FrontCamera",
  methods: {
    async startCamera() {
      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          video: {
            facingMode: "user" // front camera
          },
          audio: false
        });

        this.$refs.video.srcObject = stream;
      } catch (error) {
        console.error("Camera access denied or error:", error);
        alert("Unable to access the front camera");
      }
    }
  }
};
</script>

<style scoped>
video {
  width: 100%;
  max-width: 400px;
  border: 1px solid #ccc;
}
</style>
