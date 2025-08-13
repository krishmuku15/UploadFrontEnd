<template>
  <div class="app">
    <h1>File Uploader</h1>
    <form @submit.prevent="uploadFile">
      <input type="file" accept="image/*,video/*" @change="handleFileChange" />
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
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
<tr v-for="file in files" :key="file.id">
          <td>{{ file.fileName }}</td>
          <td>{{ file.fileSize }}</td>
          <td>{{ formatDate(file.downloadedAt) }}</td>
          <td>
            <button @click="openEditModal(file)">Edit</button>
          </td>
        </tr>
      </tbody>
    </table>
    <p v-else>No files uploaded yet.</p>
 
    <!-- Modal -->
    <div v-if="isEditModalOpen" class="modal-overlay">
      <div class="modal">
        <h3>Edit File Name</h3>
        <input v-model="editFileName" placeholder="Enter new file name" />
        <div class="modal-actions">
          <button @click="saveEdit">Save</button>
          <button @click="closeEditModal">Cancel</button>
        </div>
      </div>
    </div>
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
      uploadStatus: '',
      isEditModalOpen: false,
      editFileId: null,
      editFileName: ''
    }
  },
  methods: {
    handleFileChange(event) {
const file = event.target.files[0];
      if (!file) return;
 
      // Restrict to images & videos
      if (!file.type.startsWith('image/') && !file.type.startsWith('video/')) {
        alert('Only image and video files are allowed.');
event.target.value = '';
        this.selectedFile = null;
        return;
      }
 
      this.selectedFile = file;
    },
    async uploadFile() {
      if (!this.selectedFile) return;
      const formData = new FormData();
      formData.append('file', this.selectedFile);
 
      try {
        this.uploadStatus = 'Uploading...';
await axios.post('http://localhost:8080/files/upload', formData, {
          headers: { 'Content-Type': 'multipart/form-data' }
        });
        this.uploadStatus = 'Upload successful';
        this.selectedFile = null;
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
    openEditModal(file) {
this.editFileId = file.id;
      this.editFileName = file.fileName;
      this.isEditModalOpen = true;
    },
    closeEditModal() {
      this.isEditModalOpen = false;
      this.editFileId = null;
      this.editFileName = '';
    },
    async saveEdit() {
      if (!this.editFileName.trim()) {
        alert('Filename cannot be empty');
        return;
      }
      try {
await axios.put(`http://localhost:8080/files/${this.editFileId}`, {
          fileName: this.editFileName
        });
        this.closeEditModal();
        this.fetchFiles();
        alert('Filename updated successfully');
      } catch (err) {
        console.error(err);
        alert('Update failed');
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
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
}
.modal {
  background: white;
  padding: 20px;
  border-radius: 8px;
  min-width: 300px;
}
.modal-actions {
  margin-top: 15px;
  display: flex;
  justify-content: flex-end;
}
.modal-actions button {
  margin-left: 10px;
}
</style>