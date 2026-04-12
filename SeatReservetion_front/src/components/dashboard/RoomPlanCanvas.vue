/**
 * RoomPlanCanvas - отображение плана помещения на Canvas 2D
 * Использует тот же подход что и WallDrawingCanvas в редакторе
 */
<template>
  <div class="room-plan-canvas-container" ref="container">
    <canvas
      ref="canvas"
      class="room-plan-canvas"
      @mousedown="handleMouseDown"
      @mousemove="handleMouseMove"
      @mouseup="handleMouseUp"
      @mouseleave="handleMouseUp"
      @touchstart="handleTouchStart"
      @touchmove="handleTouchMove"
      @touchend="handleTouchEnd"
      @click="handleClick"
      @wheel="handleWheel"
    ></canvas>

    <!-- Элементы управления зумом -->
    <div class="zoom-controls">
      <button @click="zoomIn" class="zoom-btn" title="Приблизить">+</button>
      <span class="zoom-level">{{ Math.round(zoom * 100) }}%</span>
      <button @click="zoomOut" class="zoom-btn" title="Отдалить">−</button>
      <button @click="resetView" class="zoom-btn" title="Сбросить вид">⊡</button>
    </div>

    <!-- Легенда -->
    <div class="legend">
      <div class="legend-title">Рабочие места</div>
      <div class="legend-item">
        <span class="legend-color available"></span>
        <span class="legend-label">Свободно</span>
      </div>
      <div class="legend-item">
        <span class="legend-color booked"></span>
        <span class="legend-label">Занято</span>
      </div>
      <div class="legend-item">
        <span class="legend-color my-booking"></span>
        <span class="legend-label">Моё бронирование</span>
      </div>
      <div class="legend-item">
        <span class="legend-color inactive"></span>
        <span class="legend-label">Не активно</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { roomObjectsAPI } from '@/services/roomObjects'
import { useAuthStore } from '@/stores/auth'
import { getIconUrl } from '@/components/accets/index.js'
import desktopSvg from '@/components/accets/desktop.svg'

const props = defineProps({
  roomId: {
    type: Number,
    required: true
  },
  selectedDate: {
    type: String,
    default: null
  },
  fieldWidth: {
    type: Number,
    default: 50
  },
  fieldHeight: {
    type: Number,
    default: 50
  },
  disabled: {
    type: Boolean,
    default: false  // Если true - блокировка взаимодействия
  }
})

const emit = defineEmits(['workspace-click', 'workspace-hover', 'workspaces-loaded'])

const authStore = useAuthStore()
const container = ref(null)
const canvas = ref(null)
const ctx = ref(null)

// Состояние
const workspaces = ref([])
const walls = ref([])
const roomObjects = ref([]) // Другие объекты (туалеты, кухня и т.д.)
const loadedIcons = ref({}) // Кэш загруженных SVG иконок
const desktopImage = ref(null) // Кэш изображения рабочего места
const zoom = ref(1)
const offset = ref({ x: 50, y: 50 })
const isPanning = ref(false)
const lastPos = ref({ x: 0, y: 0 })
const hoveredWorkspace = ref(null)
const imageCache = ref({})
const selectedWorkspace = ref(null)

// Цвета
const wallColor = '#999'
const doorColor = '#8B4513'
const windowColor = '#87CEEB'

// Цвета рабочих мест (3 статуса: available, booked, inactive)
const workspaceColors = {
  available: '#22c55e',    // Зелёный - свободно
  booked: '#3b82f6',       // Синий - занято
  myBooking: '#8b5cf6',    // Фиолетовый - моё бронирование
  inactive: '#6b7280'      // Серый - не активно
}

// Загрузка SVG изображения
const loadSvgImage = (src) => {
  return new Promise((resolve) => {
    if (imageCache.value[src]) {
      resolve(imageCache.value[src])
      return
    }

    const img = new Image()
    img.src = src
    img.onload = () => {
      imageCache.value[src] = img
      resolve(img)
    }
    img.onerror = () => {
      resolve(null)
    }
  })
}

// Отрисовка
const draw = async () => {
  if (!ctx.value || !canvas.value) return

  const c = ctx.value
  const width = canvas.value.width
  const height = canvas.value.height

  c.clearRect(0, 0, width, height)

  // Белый фон
  c.fillStyle = '#ffffff'
  c.fillRect(0, 0, width, height)

  c.save()

  // Применяем трансформации
  c.translate(offset.value.x, offset.value.y)
  c.scale(zoom.value, zoom.value)

  // Рисуем сетку
  drawGrid(c)

  // Рисуем стены (основные)
  walls.value.forEach(wall => {
    if (wall.object_type === 'wall' && wall.points && wall.points.length >= 4) {
      c.beginPath()
      c.moveTo(wall.points[0], wall.points[1])
      for (let i = 2; i < wall.points.length; i += 2) {
        c.lineTo(wall.points[i], wall.points[i + 1])
      }
      c.strokeStyle = wallColor
      c.lineWidth = wall.thickness || 10
      c.lineCap = 'round'
      c.lineJoin = 'round'
      c.stroke()
    }
  })

  // Рисуем перегородки (тоньше основных стен)
  walls.value.forEach(wall => {
    if (wall.object_type === 'internal_wall' && wall.points && wall.points.length >= 4) {
      c.beginPath()
      c.moveTo(wall.points[0], wall.points[1])
      for (let i = 2; i < wall.points.length; i += 2) {
        c.lineTo(wall.points[i], wall.points[i + 1])
      }
      c.strokeStyle = '#999'
      c.lineWidth = wall.thickness || 5
      c.lineCap = 'round'
      c.lineJoin = 'round'
      c.stroke()
    }
  })

  // Рисуем окна
  walls.value.forEach(wall => {
    if (wall.object_type === 'window' && wall.points && wall.points.length >= 4) {
      c.beginPath()
      c.moveTo(wall.points[0], wall.points[1])
      for (let i = 2; i < wall.points.length; i += 2) {
        c.lineTo(wall.points[i], wall.points[i + 1])
      }
      c.strokeStyle = '#87CEEB'
      c.lineWidth = wall.thickness || 8
      c.lineCap = 'round'
      c.lineJoin = 'round'
      c.setLineDash([5, 3])
      c.stroke()
      c.setLineDash([])
    }
  })

  // Рисуем рабочие места
  for (const workspace of workspaces.value) {
    await drawWorkspace(c, workspace)
  }

  // Рисуем обозначения помещений (туалеты, кухня и т.д.)
  roomObjects.value.forEach(obj => {
    drawRoomLabel(c, obj)
  })

  c.restore()
}

// Отрисовка обозначений помещений (с SVG иконками)
const drawRoomLabel = (c, obj) => {
  const iconImg = loadedIcons.value[obj.object_type]
  
  if (!iconImg) return
  
  const width = obj.width || 80
  const height = obj.height || 80
  
  // Используем x,y как ЦЕНТР объекта (как в редакторе админа)
  const centerX = obj.x || 0
  const centerY = obj.y || 0
  
  c.save()
  // Транслируем в центр объекта
  c.translate(centerX, centerY)
  
  // Рисуем SVG иконку в центре (без фона и текста)
  const iconSize = Math.min(width, height)
  c.drawImage(iconImg, -iconSize / 2, -iconSize / 2, iconSize, iconSize)
  
  c.restore()
}

const drawGrid = (c) => {
  const gridSize = 20
  const fieldW = props.fieldWidth * gridSize
  const fieldH = props.fieldHeight * gridSize

  c.strokeStyle = '#e0e0e0'
  c.lineWidth = 1 / zoom.value

  for (let x = 0; x <= fieldW; x += gridSize) {
    c.beginPath()
    c.moveTo(x, 0)
    c.lineTo(x, fieldH)
    c.stroke()
  }

  for (let y = 0; y <= fieldH; y += gridSize) {
    c.beginPath()
    c.moveTo(0, y)
    c.lineTo(fieldW, y)
    c.stroke()
  }
}

const drawWorkspace = async (c, workspace) => {
  // В редакторе obj.x, obj.y - это ЦЕНТР объекта, а не левый верхний угол
  const centerX = workspace.x || 0
  const centerY = workspace.y || 0
  const width = workspace.width || 100
  const height = workspace.height || 50
  const rotation = (workspace.rotation || 0) * Math.PI / 180

  c.save()
  // Используем x,y как центр (как в редакторе)
  c.translate(centerX, centerY)
  c.rotate(rotation)

  // Фон
  c.fillStyle = workspaceColors[workspace.status] || workspaceColors.inactive
  c.globalAlpha = workspace.status === 'booked' ? 0.5 : (workspace.status === 'inactive' ? 0.3 : 1)

  // Тень для доступных и своих мест
  if (workspace.status === 'available' || workspace.status === 'myBooking') {
    c.shadowColor = workspaceColors[workspace.status]
    c.shadowBlur = 10
    c.shadowOpacity = 0.3
  }

  // Прямоугольник со скруглением (рисуем от центра)
  const radius = 4
  c.beginPath()
  c.moveTo(-width / 2 + radius, -height / 2)
  c.lineTo(width / 2 - radius, -height / 2)
  c.quadraticCurveTo(width / 2, -height / 2, width / 2, -height / 2 + radius)
  c.lineTo(width / 2, height / 2 - radius)
  c.quadraticCurveTo(width / 2, height / 2, width / 2 - radius, height / 2)
  c.lineTo(-width / 2 + radius, height / 2)
  c.quadraticCurveTo(-width / 2, height / 2, -width / 2, height / 2 - radius)
  c.lineTo(-width / 2, -height / 2 + radius)
  c.quadraticCurveTo(-width / 2, -height / 2, -width / 2 + radius, -height / 2)
  c.closePath()
  c.fill()

  c.shadowBlur = 0
  c.globalAlpha = 1

  // SVG иконка рабочего места
  if (desktopImage.value) {
    const iconSize = Math.min(width, height)
    c.drawImage(desktopImage.value, -iconSize / 2, -iconSize / 2, iconSize, iconSize)
  }

  c.restore()
}

// Обработчики событий (мышь)
const handleMouseDown = (e) => {
  // Только левая кнопка мыши для навигации
  if (e.button !== 0) return

  isPanning.value = true
  lastPos.value = { x: e.clientX, y: e.clientY }
}

const handleMouseMove = (e) => {
  if (!isPanning.value) return

  const dx = e.clientX - lastPos.value.x
  const dy = e.clientY - lastPos.value.y

  offset.value = {
    x: offset.value.x + dx,
    y: offset.value.y + dy
  }

  lastPos.value = { x: e.clientX, y: e.clientY }
  draw()
}

const handleMouseUp = (e) => {
  isPanning.value = false
}

// Touch-обработчики для мобильных устройств
let touchStartTime = 0
let touchStartPos = { x: 0, y: 0 }
const TAP_THRESHOLD = 10 // пикселей — допустимое смещение для tap
const TAP_MAX_TIME = 300 // мс — максимальное время для tap

const handleTouchStart = (e) => {
  if (e.touches.length === 1) {
    e.preventDefault()
    isPanning.value = true
    lastPos.value = {
      x: e.touches[0].clientX,
      y: e.touches[0].clientY
    }
    touchStartTime = Date.now()
    touchStartPos = {
      x: e.touches[0].clientX,
      y: e.touches[0].clientY
    }
  }
}

const handleTouchMove = (e) => {
  if (!isPanning.value || e.touches.length !== 1) return

  e.preventDefault()

  const dx = e.touches[0].clientX - lastPos.value.x
  const dy = e.touches[0].clientY - lastPos.value.y

  offset.value = {
    x: offset.value.x + dx,
    y: offset.value.y + dy
  }

  lastPos.value = {
    x: e.touches[0].clientX,
    y: e.touches[0].clientY
  }

  draw()
}

const handleTouchEnd = (e) => {
  isPanning.value = false

  // Проверяем, был ли это tap (короткое касание без перемещения)
  if (e.changedTouches.length === 1) {
    const touchEndPos = {
      x: e.changedTouches[0].clientX,
      y: e.changedTouches[0].clientY
    }

    const elapsed = Date.now() - touchStartTime
    const dx = touchEndPos.x - touchStartPos.x
    const dy = touchEndPos.y - touchStartPos.y
    const distance = Math.sqrt(dx * dx + dy * dy)

    // Если это tap — обрабатываем как клик
    if (distance < TAP_THRESHOLD && elapsed < TAP_MAX_TIME) {
      // Создаём фейковый event для handleWorkspaceTap
      handleWorkspaceTap(touchEndPos)
    }
  }
}

// Обработка tap на мобильных (аналог handleClick)
const handleWorkspaceTap = (touchPos) => {
  if (props.disabled) {
    console.log('Помещение не активно, касание заблокировано')
    return
  }

  const rect = canvas.value.getBoundingClientRect()
  const touchX = (touchPos.x - rect.left - offset.value.x) / zoom.value
  const touchY = (touchPos.y - rect.top - offset.value.y) / zoom.value

  for (const ws of workspaces.value) {
    const x = ws.x || 0
    const y = ws.y || 0
    const width = ws.width || 100
    const height = ws.height || 50

    if (touchX >= x - width / 2 && touchX <= x + width / 2 &&
        touchY >= y - height / 2 && touchY <= y + height / 2) {

      if (ws.status === 'inactive') {
        console.log(`Рабочее место "${ws.name}" не активно, касание заблокировано`)
        return
      }

      if (ws.status === 'available' || ws.status === 'myBooking') {
        selectedWorkspace.value = ws
        emit('workspace-click', ws)
      }
      return
    }
  }
}

const handleClick = (e) => {
  // Если компонент заблокирован - игнорируем клики
  if (props.disabled) {
    console.log('Помещение не активно, клики заблокированы')
    return
  }
  
  // Проверяем, был ли это клик (не перетаскивание)
  if (isPanning.value) return
  
  const rect = canvas.value.getBoundingClientRect()
  const mouseX = (e.clientX - rect.left - offset.value.x) / zoom.value
  const mouseY = (e.clientY - rect.top - offset.value.y) / zoom.value

  // Проверяем клик по рабочему месту
  for (const ws of workspaces.value) {
    const x = ws.x || 0
    const y = ws.y || 0
    const width = ws.width || 100
    const height = ws.height || 50
    
    // Проверяем попадание в прямоугольник
    if (mouseX >= x - width / 2 && mouseX <= x + width / 2 &&
        mouseY >= y - height / 2 && mouseY <= y + height / 2) {
      
      // Проверяем что место не заблокировано
      if (ws.status === 'inactive') {
        console.log(`Рабочее место "${ws.name}" не активно, клик заблокирован`)
        return
      }
      
      // Только свободные места или свои бронирования
      if (ws.status === 'available' || ws.status === 'myBooking') {
        selectedWorkspace.value = ws
        emit('workspace-click', ws)
      }
      return
    }
  }
}

const handleWheel = (e) => {
  // Зум колесиком работает только при зажатой Ctrl
  if (!e.ctrlKey) {
    return
  }
  
  e.preventDefault()

  const scaleBy = 1.1
  const rect = canvas.value.getBoundingClientRect()
  const mouseX = e.clientX - rect.left - offset.value.x
  const mouseY = e.clientY - rect.top - offset.value.y

  const direction = e.deltaY > 0 ? -1 : 1
  const newZoom = direction > 0
    ? Math.min(zoom.value * scaleBy, 5)
    : Math.max(zoom.value / scaleBy, 0.2)

  zoom.value = newZoom

  offset.value = {
    x: e.clientX - rect.left - mouseX * (newZoom / zoom.value),
    y: e.clientY - rect.top - mouseY * (newZoom / zoom.value)
  }

  draw()
}

const zoomIn = () => {
  zoom.value = Math.min(zoom.value * 1.2, 5)
  draw()
}

const zoomOut = () => {
  zoom.value = Math.max(zoom.value / 1.2, 0.2)
  draw()
}

const resetView = () => {
  centerView()
  draw()
}

const centerView = () => {
  if (!container.value || !canvas.value) return

  // Собираем границы контента (стены + рабочие места)
  let minX = Infinity, maxX = -Infinity
  let minY = Infinity, maxY = -Infinity

  // Границы стен
  walls.value.forEach(wall => {
    if (wall.points && wall.points.length >= 4) {
      for (let i = 0; i < wall.points.length; i += 2) {
        minX = Math.min(minX, wall.points[i])
        maxX = Math.max(maxX, wall.points[i])
        minY = Math.min(minY, wall.points[i + 1])
        maxY = Math.max(maxY, wall.points[i + 1])
      }
    }
  })

  // Границы рабочих мест
  workspaces.value.forEach(ws => {
    const x = ws.x || 0
    const y = ws.y || 0
    const w = ws.width || 100
    const h = ws.height || 50
    minX = Math.min(minX, x - w / 2)
    maxX = Math.max(maxX, x + w / 2)
    minY = Math.min(minY, y - h / 2)
    maxY = Math.max(maxY, y + h / 2)
  })

  // Если ничего не найдено — ставим дефолтный offset
  if (minX === Infinity) {
    offset.value = { x: 100, y: 100 }
    zoom.value = 1
    return
  }

  const padding = 60
  const contentWidth = (maxX - minX) + padding * 2
  const contentHeight = (maxY - minY) + padding * 2

  // Используем размер КОНТЕЙНЕРА (видимая область), а не canvas
  const containerWidth = container.value.clientWidth
  const containerHeight = container.value.clientHeight

  // Вычисляем зум чтобы контент вписался в видимую область
  const scaleX = containerWidth / contentWidth
  const scaleY = containerHeight / contentHeight
  const newZoom = Math.min(scaleX, scaleY, 2)

  zoom.value = newZoom

  // Середина контента в мировых координатах
  const contentCenterX = (minX + maxX) / 2
  const contentCenterY = (minY + maxY) / 2

  // Offset = середина контейнера - середина контента * зум
  offset.value = {
    x: containerWidth / 2 - contentCenterX * newZoom,
    y: containerHeight / 2 - contentCenterY * newZoom
  }
}

// Предзагрузка SVG иконок
const loadIconsForObjects = async (objects) => {
  const iconTypes = [...new Set(objects.map(obj => obj.object_type))]
  const promises = iconTypes.map(async (type) => {
    const iconUrl = getIconUrl(type)
    if (iconUrl && !loadedIcons.value[type]) {
      return new Promise((resolve) => {
        const img = new Image()
        img.src = iconUrl
        img.onload = () => {
          loadedIcons.value[type] = img
          resolve()
        }
        img.onerror = () => resolve()
      })
    }
  })
  await Promise.all(promises)
}

// Загрузка данных
const loadRoomPlan = async () => {
  if (!props.roomId) return

  try {
    // Загружаем план
    const plan = await roomObjectsAPI.getRoomPlan(props.roomId)
    const allObjects = plan.objects || []

    // Предзагружаем SVG иконки для объектов
    await loadIconsForObjects(allObjects)

    // Обрабатываем стены
    walls.value = allObjects
      .filter(obj => ['wall', 'internal_wall', 'window'].includes(obj.object_type))
      .map(obj => {
        if (obj.properties && obj.properties.points) {
          const rawPoints = obj.properties.points
          let flatPoints = []

          if (Array.isArray(rawPoints)) {
            if (rawPoints.length > 0 && typeof rawPoints[0] === 'object') {
              flatPoints = rawPoints.flatMap(p => [p.x || 0, p.y || 0])
            } else {
              flatPoints = rawPoints.map(p => typeof p === 'number' ? p : 0)
            }
          }

          return { ...obj, points: flatPoints }
        }
        return { ...obj, points: [obj.x || 0, obj.y || 0, (obj.x || 0) + (obj.width || 100), (obj.y || 0)] }
      })

    // Обрабатываем другие объекты (туалеты, кухня и т.д.)
    roomObjects.value = allObjects
      .filter(obj => ['toilet_female', 'toilet_male', 'kitchen', 'restroom', 'meeting_room', 'printer', 'staircase'].includes(obj.object_type))
      .map(obj => {
        // Получаем координаты из points или из x,y
        let x = obj.x || 0
        let y = obj.y || 0
        
        // Если есть points, берём первую точку
        if (obj.properties && obj.properties.points && obj.properties.points.length > 0) {
          const points = obj.properties.points
          if (Array.isArray(points) && points.length >= 2) {
            x = typeof points[0] === 'object' ? points[0].x : points[0]
            y = typeof points[0] === 'object' ? points[0].y : points[1]
          }
        }
        
        return {
          ...obj,
          x: x,
          y: y,
          width: obj.width || 80,
          height: obj.height || 80
        }
      })

    // Загружаем рабочие места
    const data = await roomObjectsAPI.getWorkspacesWithLocations(props.roomId, props.selectedDate)
    console.log('Загруженные рабочие места:', data)
    
    const userId = authStore.user?.id
    console.log('Текущий userId:', userId)

    workspaces.value = data.map(ws => {
      // Backend теперь сам определяет статус: available, booked, inactive
      // Нам нужно только определить "myBooking"
      const booking = ws.current_booking || ws.currentBooking
      
      // Проверяем это ли наше бронирование И оно активное (status_id=13 confirmed)
      const CONFIRMED_STATUS = 13
      const isMyBooking = booking && booking.account_id === userId && booking.status_id === CONFIRMED_STATUS
      
      console.log(`Workspace ${ws.name}:`)
      console.log(`  - backend_status: ${ws.status}`)
      console.log(`  - booking: ${booking ? `{id: ${booking.id}, account_id: ${booking.account_id}, status_id: ${booking.status_id}}` : 'null'}`)
      console.log(`  - isMyBooking: ${isMyBooking}`)
      console.log(`  - final_status: ${isMyBooking ? 'myBooking' : ws.status}`)
      
      return {
        ...ws,
        status: isMyBooking ? 'myBooking' : ws.status,
        currentBooking: booking,
        current_booking: booking
      }
    })

    console.log('Обработанные рабочие места:', workspaces.value)

    // Отправляем статистику
    emit('workspaces-loaded', workspaces.value)

    // Центрируем
    centerView()

    // Рисуем
    await draw()
  } catch (error) {
    console.error('Ошибка загрузки плана:', error)
  }
}

// Lifecycle
onMounted(() => {
  if (canvas.value) {
    ctx.value = canvas.value.getContext('2d')
    
    // Устанавливаем размеры
    const resize = () => {
      if (container.value && canvas.value) {
        // Размер canvas = размер поля (в пикселях) + запас для панорамирования
        const gridSize = 20
        const fieldW = props.fieldWidth * gridSize
        const fieldH = props.fieldHeight * gridSize
        const padding = 1000 // запас вокруг поля

        canvas.value.width = fieldW + padding * 2
        canvas.value.height = fieldH + padding * 2

        draw()
      }
    }
    
    resize()
    window.addEventListener('resize', resize)

    // Предзагружаем SVG иконку рабочего места
    const img = new Image()
    img.src = desktopSvg
    img.onload = () => {
      desktopImage.value = img
      draw()
    }
    
    // Загружаем план
    loadRoomPlan()

    onUnmounted(() => {
      window.removeEventListener('resize', resize)
    })
  }
})

// Watchers
watch(() => props.selectedDate, loadRoomPlan)
watch(() => props.roomId, loadRoomPlan)

// Экспортируем методы
defineExpose({
  centerView,
  resetView,
  refreshPlan: loadRoomPlan  // Добавляем метод обновления
})
</script>

<style scoped>
.room-plan-canvas-container {
  position: relative;
  width: 100%;
  /* Фиксированная высота, без прокрутки — панорамирование через drag */
  height: 600px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.98) 0%, rgba(248, 249, 250, 0.98) 100%);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 16px rgba(102, 126, 234, 0.15);
}

/* Скрываем полосы прокрутки для всех браузеров */
.room-plan-canvas-container::-webkit-scrollbar {
  display: none;
}

.room-plan-canvas-container {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.room-plan-canvas {
  /* Canvas больше контейнера для панорамирования */
  display: block;
  cursor: grab;
  touch-action: none;
}

.room-plan-canvas:active {
  cursor: grabbing;
}

/* Адаптивность для планшетов */
@media (max-width: 1024px) {
  .room-plan-canvas-container {
    height: 500px;
  }
}

/* Мобильные устройства */
@media (max-width: 768px) {
  .room-plan-canvas-container {
    height: 450px;
    border-radius: var(--radius-lg);
  }
}

/* Маленькие мобильные */
@media (max-width: 480px) {
  .room-plan-canvas-container {
    height: 400px;
    border-radius: var(--radius-md);
  }
}

.zoom-controls {
  position: absolute;
  bottom: 1rem;
  right: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  background: white;
  padding: 0.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.zoom-btn {
  width: 36px;
  height: 36px;
  border: 1px solid rgba(102, 126, 234, 0.3);
  border-radius: 6px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.05) 0%, rgba(118, 75, 162, 0.05) 100%);
  cursor: pointer;
  font-size: 1.25rem;
  color: #667eea;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.zoom-btn:hover {
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.15) 0%, rgba(118, 75, 162, 0.15) 100%);
}

.zoom-level {
  text-align: center;
  font-size: 0.85rem;
  color: #666;
  padding: 0.25rem 0;
}

.legend {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: white;
  padding: 0.75rem 1rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.legend-color {
  width: 16px;
  height: 16px;
  border-radius: 4px;
}

.legend-color.available {
  background: #22c55e;
}

.legend-color.booked {
  background: #3b82f6;
}

.legend-color.my-booking {
  background: #8b5cf6;
}

.legend-color.inactive {
  background: #6b7280;
}

.legend-label {
  font-size: 0.85rem;
  color: #333;
}

.legend-title {
  font-weight: 600;
  font-size: 0.8rem;
  color: #666;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.legend-line {
  width: 24px;
  height: 4px;
  border-radius: 2px;
}

.legend-line.wall {
  background: #333;
  height: 8px;
}

.legend-line.internal-wall {
  background: #999;
  height: 4px;
}

.legend-line.window {
  background: #87CEEB;
  border: 2px dashed #666;
}

.legend-icon {
  font-size: 1.25rem;
}

/* Мобильные стили для легенды и зума */
@media (max-width: 768px) {
  .legend {
    top: 0.5rem;
    right: 0.5rem;
    padding: 0.5rem 0.625rem;
    gap: 0.3rem;
  }

  .legend-title {
    font-size: 10px;
  }

  .legend-item {
    gap: 0.3rem;
  }

  .legend-color {
    width: 10px;
    height: 10px;
    border-radius: 3px;
  }

  .legend-label {
    font-size: 10px;
  }

  .zoom-controls {
    bottom: 0.5rem;
    right: 0.5rem;
    padding: 0.3rem;
    gap: 0.3rem;
  }

  .zoom-btn {
    width: 30px;
    height: 30px;
    font-size: 1rem;
  }

  .zoom-level {
    font-size: 10px;
    padding: 0.15rem 0;
  }
}

@media (max-width: 480px) {
  .legend {
    top: 0.3rem;
    right: 0.3rem;
    padding: 0.375rem 0.5rem;
    gap: 0.25rem;
    border-radius: 6px;
  }

  .legend-title {
    font-size: 9px;
    margin-bottom: 0.1rem;
  }

  .legend-item {
    gap: 0.25rem;
  }

  .legend-color {
    width: 8px;
    height: 8px;
    border-radius: 2px;
  }

  .legend-label {
    font-size: 9px;
  }

  .zoom-controls {
    bottom: 0.3rem;
    right: 0.3rem;
    padding: 0.25rem;
    gap: 0.25rem;
    border-radius: 6px;
  }

  .zoom-btn {
    width: 26px;
    height: 26px;
    font-size: 0.9rem;
    border-radius: 4px;
  }

  .zoom-level {
    font-size: 9px;
    padding: 0.1rem 0;
  }
}
</style>
