<template>
  <div class="app">
    <h1>File Uploader</h1>
    <form @submit.prevent="uploadFile">
      <input type="file" @change="handleFileChange" />
      <button type="submit" :disabled="!selectedFile">Upload</button>
    </form>
    <p v-if="uploadStatus" class="status">{{ uploadStatus }}</p>
    <hr />
    <h2>Uploaded Files</h2>
    <button @click="fetchFiles">Refresh</button>
    <table v-if="files.length > 0">
      <thead>
        <tr>
          <th>File Name</th>
          <th>Size (bytes)</th>
          <th>Uploaded At</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="file in files" :key="file.id">
          <td>{{ file.fileName }}</td>
          <td>{{ file.fileSize }}</td>
          <td>{{ formatDate(file.downloadedAt) }}</td>
        </tr>
      </tbody>
    </table>
    <p v-else>No files uploaded yet.</p>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'App',
  data() {
    return {
      selectedFile: null,
      files: [],
      uploadStatus: ''
    }
  },
  methods: {
    handleFileChange(event) {
      this.selectedFile = event.target.files[0];
    },
    async uploadFile() {
      if (!this.selectedFile) return;
      const formData = new FormData();
      formData.append('file', this.selectedFile);
      try {
        this.uploadStatus = 'Uploading...';
        const res = await axios.post('http://localhost:8080/files/upload', formData, {
          headers: { 'Content-Type': 'multipart/form-data' },
          timeout: 0
        });
        this.uploadStatus = `Uploaded: ${res.data.fileName}`;
        this.fetchFiles();
      } catch (err) {
        console.error(err);
        this.uploadStatus = 'Upload failed';
      }
    },
    async fetchFiles() {
      try {
        const res = await axios.get('http://localhost:8080/files');
        this.files = res.data;
      } catch (err) {
        console.error(err);
      }
    },
    formatDate(dateStr) {
      if (!dateStr) return '';
      return new Date(dateStr).toLocaleString();
    }
  },
  mounted() {
    this.fetchFiles();
  }
}
</script>

<style>
.app {
  font-family: Arial, sans-serif;
  margin: 20px;
}
button {
  margin-left: 10px;
}
.status {
  color: green;
  margin-top: 5px;
}
table {
  border-collapse: collapse;
  width: 100%;
  margin-top: 10px;
}
th, td {
  border: 1px solid #ccc;
  padding: 8px;
}
</style>
