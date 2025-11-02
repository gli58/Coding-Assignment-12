# Web Component Library - Storybook Documentation

**Student:** Gavin Li
**Branch:** storybook-8083 (Port modified from 6006 to 8083)

---

## Changes in This Branch
- ✅ Storybook port changed from **6006** to **8083**
- ✅ Modified `nginx-storybook.conf` (listen 8083)
- ✅ Modified `Dockerfile.storybook` (EXPOSE 8083)

---

## Docker Deployment

### Build Image
```bash
docker build -t li_gavin_storybook -f Dockerfile.storybook .
```

### Run Container
```bash
docker run -d --name li_gavin_storybook -p 8083:8083 li_gavin_storybook
```

### Access

http://127.0.0.1:8083

### Stop and Remove
```bash
docker stop li_gavin_storybook
docker rm li_gavin_storybook
```

---

## Modified Files

1. **nginx-storybook.conf** - Changed `listen 6006` to `listen 8083`
2. **Dockerfile.storybook** - Changed `EXPOSE 6006` to `EXPOSE 8083`

---

## Components
- Button, Label, Text, Dropdown, Radio, Card, Img, HeroImage, Table

## Testing
```bash
npm test
```

---

