<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch, useId } from 'vue'
import { ShaderDisplacementGenerator, fragmentShaders } from './shader-utils'
import { displacementMap, polarDisplacementMap, prominentDisplacementMap } from './utils'

/**
 * LiquidGlass Component
 * 
 * A high-performance, shader-like liquid glass effect component using SVG filters and CSS transforms.
 */

// ----------------------------------------------------------------------
// 1. Type Definitions & Props
// ----------------------------------------------------------------------

const props = withDefaults(defineProps<{
  /** Scale of the liquid displacement effect. Higher values = more distortion. */
  displacementScale?: number
  /** Amount of background blur (backdrop-filter). */
  blurAmount?: number
  /** Color saturation of the background content. */
  saturation?: number
  /** Intensity of the chromatic aberration (RGB split) at edges. */
  aberrationIntensity?: number
  /** Physical elasticity factor for the mouse-follow effect. */
  elasticity?: number
  /** Border radius of the glass container in pixels. */
  cornerRadius?: number
  /** Padding inside the glass container. */
  padding?: string
  /** Global mouse position override (optional). */
  globalMousePos?: { x: number; y: number }
  /** Mouse offset relative to center override (optional). */
  mouseOffset?: { x: number; y: number }
  /** External container element reference for mouse tracking (optional). */
  mouseContainer?: HTMLElement | null
  /** Enable "Over Light" mode for darker backgrounds. */
  overLight?: boolean
  /** Displacement map pattern mode. */
  mode?: 'standard' | 'polar' | 'prominent' | 'shader'
}>(), {
  displacementScale: 70,
  blurAmount: 0.0625,
  saturation: 140,
  aberrationIntensity: 2,
  elasticity: 0.15,
  cornerRadius: 999,
  padding: '24px 32px',
  overLight: false,
  mode: 'standard'
})

// ----------------------------------------------------------------------
// 2. State Management
// ----------------------------------------------------------------------

const rootRef = ref<HTMLDivElement | null>(null)
const glassRef = ref<HTMLDivElement | null>(null)
const isHovered = ref(false)
const isActive = ref(false)
const glassSize = ref({ width: 270, height: 69 })
const internalGlobalMousePos = ref({ x: 0, y: 0 })
const internalMouseOffset = ref({ x: 0, y: 0 })
const shaderMapUrl = ref<string>('')

// Unique ID for SVG filters to prevent conflicts when multiple components exist
const filterId = useId()
const isFirefox = navigator.userAgent.toLowerCase().includes('firefox')

// Merge external props with internal state
const globalMousePos = computed(() => props.globalMousePos || internalGlobalMousePos.value)
const mouseOffset = computed(() => props.mouseOffset || internalMouseOffset.value)

// ----------------------------------------------------------------------
// 3. Shader & Displacement Logic
// ----------------------------------------------------------------------

const generateShaderMap = (width: number, height: number): string => {
  const generator = new ShaderDisplacementGenerator({
    width,
    height,
    fragment: fragmentShaders.liquidGlass,
  })
  const url = generator.updateShader()
  generator.destroy()
  return url
}

const getMapUrl = (mode: string, shaderUrl?: string) => {
  switch (mode) {
    case 'standard': return displacementMap
    case 'polar': return polarDisplacementMap
    case 'prominent': return prominentDisplacementMap
    case 'shader': return shaderUrl || displacementMap
    default: return displacementMap
  }
}

// Re-generate shader when size or mode changes
watch(
  [() => props.mode, () => glassSize.value.width, () => glassSize.value.height],
  () => {
    if (props.mode === 'shader' && glassSize.value.width > 0) {
      shaderMapUrl.value = generateShaderMap(glassSize.value.width, glassSize.value.height)
    }
  },
  { immediate: true }
)

const currentMapUrl = computed(() => getMapUrl(props.mode, shaderMapUrl.value))

// ----------------------------------------------------------------------
// 4. Mouse Tracking & Interaction
// ----------------------------------------------------------------------

const handleMouseMove = (e: MouseEvent) => {
  const container = props.mouseContainer || glassRef.value
  if (!container) return

  const rect = container.getBoundingClientRect()
  const centerX = rect.left + rect.width / 2
  const centerY = rect.top + rect.height / 2

  // Update internal state
  internalMouseOffset.value = {
    x: ((e.clientX - centerX) / rect.width) * 100,
    y: ((e.clientY - centerY) / rect.height) * 100,
  }
  internalGlobalMousePos.value = { x: e.clientX, y: e.clientY }
}

const updateGlassSize = () => {
  if (glassRef.value) {
    const rect = glassRef.value.getBoundingClientRect()
    glassSize.value = { width: rect.width, height: rect.height }
  }
}

onMounted(() => {
  // Setup Resize Observer
  window.addEventListener('resize', updateGlassSize)
  // Initial size check
  updateGlassSize()

  // Setup Mouse Listener (if not controlled externally)
  if (!props.globalMousePos) {
    const container = props.mouseContainer || glassRef.value
    if (container) {
      container.addEventListener('mousemove', handleMouseMove)
    }
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', updateGlassSize)
  const container = props.mouseContainer || glassRef.value
  if (container) {
    container.removeEventListener('mousemove', handleMouseMove)
  }
})

// ----------------------------------------------------------------------
// 5. Physics & Transformations
// ----------------------------------------------------------------------

/**
 * Calculates a fade factor (0 to 1) based on cursor distance from the element.
 * Used to smoothly stop the effect when the mouse moves far away.
 */
const activationFactor = computed(() => {
  if (!glassRef.value) return 0
  
  const pos = globalMousePos.value
  if (!pos.x || !pos.y) return 0

  const rect = glassRef.value.getBoundingClientRect()
  const centerX = rect.left + rect.width / 2
  const centerY = rect.top + rect.height / 2
  
  const distX = Math.max(0, Math.abs(pos.x - centerX) - glassSize.value.width / 2)
  const distY = Math.max(0, Math.abs(pos.y - centerY) - glassSize.value.height / 2)
  const dist = Math.sqrt(distX * distX + distY * distY)

  const zone = 200 // Activation radius in pixels
  return dist > zone ? 0 : 1 - dist / zone
})

/**
 * Calculates the elastic stretching of the glass pill.
 */
const directionalTransform = computed(() => {
  const factor = activationFactor.value
  if (factor === 0) return "translate(-50%, -50%) scale(1)"

  const rect = glassRef.value?.getBoundingClientRect()
  if (!rect) return "translate(-50%, -50%) scale(1)"

  const centerX = rect.left + rect.width / 2
  const centerY = rect.top + rect.height / 2
  
  const deltaX = globalMousePos.value.x - centerX
  const deltaY = globalMousePos.value.y - centerY
  const dist = Math.sqrt(deltaX * deltaX + deltaY * deltaY)

  // Elastic Translation
  const transX = deltaX * props.elasticity * 0.1 * factor
  const transY = deltaY * props.elasticity * 0.1 * factor

  // Directional Scaling
  let scaleX = 1
  let scaleY = 1

  if (dist > 0) {
    const normX = deltaX / dist
    const normY = deltaY / dist
    const strength = Math.min(dist / 300, 1) * props.elasticity * factor
    
    scaleX = 1 + Math.abs(normX) * strength * 0.3 - Math.abs(normY) * strength * 0.15
    scaleY = 1 + Math.abs(normY) * strength * 0.3 - Math.abs(normX) * strength * 0.15
  }

  const finalScale = isActive.value ? "scale(0.96)" : `scaleX(${Math.max(0.8, scaleX)}) scaleY(${Math.max(0.8, scaleY)})`
  
  return `translate(calc(-50% + ${transX}px), calc(-50% + ${transY}px)) ${finalScale}`
})

// ----------------------------------------------------------------------
// 6. Style Computation
// ----------------------------------------------------------------------

const filterConfig = computed(() => {
  const scale = props.overLight ? props.displacementScale * 0.5 : props.displacementScale
  const sign = props.mode === 'shader' ? 1 : -1
  const intensity = props.aberrationIntensity

  return {
    scale,
    r: scale * sign,
    g: scale * (sign - intensity * 0.05),
    b: scale * (sign - intensity * 0.1),
    stop: `${Math.max(30, 80 - intensity * 2)}%`,
    blur: Math.max(0.1, 0.5 - intensity * 0.1),
    matrix: `0 ${intensity * 0.05} 1`
  }
})

// Dynamic border gradients based on mouse angle
const borderGradient = computed(() => {
  const x = Math.abs(mouseOffset.value.x)
  const y = mouseOffset.value.y
  const deg = 135 + mouseOffset.value.x * 1.2
  
  // Layer 1 (Screen blend)
  const l1 = `linear-gradient(${deg}deg, rgba(255,255,255,0) 0%, rgba(255,255,255,${0.12 + x * 0.008}) ${Math.max(10, 33 + y * 0.3)}%, rgba(255,255,255,${0.4 + x * 0.012}) ${Math.min(90, 66 + y * 0.4)}%, rgba(255,255,255,0) 100%)`
  
  // Layer 2 (Overlay blend)
  const l2 = `linear-gradient(${deg}deg, rgba(255,255,255,0) 0%, rgba(255,255,255,${0.32 + x * 0.008}) ${Math.max(10, 33 + y * 0.3)}%, rgba(255,255,255,${0.6 + x * 0.012}) ${Math.min(90, 66 + y * 0.4)}%, rgba(255,255,255,0) 100%)`
  
  return { l1, l2 }
})

defineExpose({
  el: rootRef,
  glass: glassRef
})
</script>

<template>
  <div class="lg-root" ref="rootRef">
    <!-- 
      SVG Filter Definition (Hidden)
    -->
    <svg class="lg-filter-def" aria-hidden="true">
      <defs>
        <radialGradient :id="`${filterId}-edge`" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="black" stop-opacity="0" />
          <stop :offset="filterConfig.stop" stop-color="black" stop-opacity="0" />
          <stop offset="100%" stop-color="white" stop-opacity="1" />
        </radialGradient>
        
        <filter :id="filterId" x="-35%" y="-35%" width="170%" height="170%" colorInterpolationFilters="sRGB">
          <feImage result="MAP" :href="currentMapUrl" preserveAspectRatio="xMidYMid slice" x="0" y="0" width="100%" height="100%" />
          <feColorMatrix in="MAP" type="matrix" values="0.3 0.3 0.3 0 0  0.3 0.3 0.3 0 0  0.3 0.3 0.3 0 0  0 0 0 1 0" result="EDGE_INT" />
          <feComponentTransfer in="EDGE_INT" result="EDGE_MASK"><feFuncA type="discrete" :tableValues="filterConfig.matrix" /></feComponentTransfer>
          <feOffset in="SourceGraphic" result="CENTER" />
          
          <!-- RGB Split Displacement -->
          <feDisplacementMap in="SourceGraphic" in2="MAP" :scale="filterConfig.r" xChannelSelector="R" yChannelSelector="B" result="R_DISP" />
          <feColorMatrix in="R_DISP" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="R" />
          
          <feDisplacementMap in="SourceGraphic" in2="MAP" :scale="filterConfig.g" xChannelSelector="R" yChannelSelector="B" result="G_DISP" />
          <feColorMatrix in="G_DISP" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 0 0 0  0 0 0 1 0" result="G" />
          
          <feDisplacementMap in="SourceGraphic" in2="MAP" :scale="filterConfig.b" xChannelSelector="R" yChannelSelector="B" result="B_DISP" />
          <feColorMatrix in="B_DISP" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 1 0 0  0 0 0 1 0" result="B" />
          
          <feBlend in="G" in2="B" mode="screen" result="GB" />
          <feBlend in="R" in2="GB" mode="screen" result="RGB" />
          <feGaussianBlur in="RGB" :stdDeviation="filterConfig.blur" result="BLUR" />
          
          <!-- Compositing -->
          <feComposite in="BLUR" in2="EDGE_MASK" operator="in" result="EDGE" />
          <feComponentTransfer in="EDGE_MASK" result="INV_MASK"><feFuncA type="table" tableValues="1 0" /></feComponentTransfer>
          <feComposite in="CENTER" in2="INV_MASK" operator="in" result="CLEAN" />
          <feComposite in="EDGE" in2="CLEAN" operator="over" />
        </filter>
      </defs>
    </svg>

    <!-- 
      Base Layer (OverLight Backgrounds)
    -->
    <div class="lg-layer lg-bg-base" :class="{ 'lg-visible': overLight }" :style="{ transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width}px`, height: `${glassSize.height}px` }" />
    <div class="lg-layer lg-bg-overlay" :class="{ 'lg-visible': overLight }" :style="{ transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width}px`, height: `${glassSize.height}px` }" />

    <!-- 
      Main Glass Container 
    -->
    <div 
      ref="glassRef" 
      class="lg-container"
      :class="{ 'lg-active': isActive }"
      :style="{ transform: directionalTransform }"
      @mouseenter="isHovered = true"
      @mouseleave="isHovered = false"
      @mousedown="isActive = true"
      @mouseup="isActive = false"
    >
      <div class="lg-inner" :style="{ borderRadius: `${cornerRadius}px`, padding: padding, boxShadow: overLight ? '0px 16px 70px rgba(0,0,0,0.75)' : '0px 12px 40px rgba(0,0,0,0.25)' }">
        <!-- The Warp Layer (Applies the SVG Filter) -->
        <span class="lg-warp" :style="{ 
          filter: isFirefox ? undefined : `url(#${filterId})`,
          backdropFilter: `blur(${(overLight ? 12 : 4) + blurAmount * 32}px) saturate(${saturation}%)`
        }" />
        
        <!-- Content Layer (Keeps content sharp) -->
        <div class="lg-content" :style="{ textShadow: overLight ? 'none' : '0px 2px 12px rgba(0,0,0,0.4)' }">
          <slot />
        </div>
      </div>
    </div>

    <!-- 
      Border Layers (Dynamic Gradients)
    -->
    <span class="lg-border lg-border-1" :style="{ background: borderGradient.l1, transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width}px`, height: `${glassSize.height}px` }" />
    <span class="lg-border lg-border-2" :style="{ background: borderGradient.l2, transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width}px`, height: `${glassSize.height}px` }" />

    <!-- 
      Interactive Hover Effects
    -->
    <template v-if="$attrs.onClick || $attrs['onClick']">
      <div class="lg-effect lg-hover-glow" :style="{ opacity: isHovered || isActive ? 0.5 : 0, transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width + 1}px`, height: `${glassSize.height}px` }" />
      <div class="lg-effect lg-active-flash" :style="{ opacity: isActive ? 0.5 : 0, transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width + 1}px`, height: `${glassSize.height}px` }" />
      <div class="lg-effect lg-specular" :style="{ opacity: isHovered ? 0.4 : isActive ? 0.8 : 0, transform: directionalTransform, borderRadius: `${cornerRadius}px`, width: `${glassSize.width + 1}px`, height: `${glassSize.height}px` }" />
    </template>
  </div>
</template>

<style scoped>
/* 
  Core Layout 
*/
.lg-root {
  position: relative;
  isolation: isolate;
  /* Allow the root to determine size based on content or be explicitly sized */
  display: inline-block; 
}

.lg-filter-def {
  position: absolute;
  width: 0;
  height: 0;
  pointer-events: none;
  visibility: hidden;
}

/* 
  Layers & Positioning 
*/
.lg-layer, .lg-border, .lg-effect {
  position: absolute;
  top: 50%;
  left: 50%;
  pointer-events: none;
  transition: transform 0.2s ease-out, opacity 0.2s ease;
}

/* Backgrounds */
.lg-bg-base {
  background-color: black;
  opacity: 0;
}
.lg-bg-overlay {
  background-color: black;
  mix-blend-mode: overlay;
  opacity: 0;
}
.lg-visible {
  opacity: 1 !important;
  &.lg-bg-base { opacity: 0.2 !important; }
}

/* 
  Main Container 
*/
.lg-container {
  position: relative;
  top: 50%;
  left: 50%;
  transition: transform 0.2s ease-out;
  /* Ensure attributes fallthrough works naturally on the container logic */
  display: inline-flex;
}

.lg-inner {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 24px;
  overflow: hidden;
  transition: all 0.2s ease-in-out;
}

.lg-warp {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.lg-content {
  position: relative;
  z-index: 1;
  color: white;
  font-family: system-ui, -apple-system, sans-serif;
  font-weight: 500;
  font-size: 20px;
  line-height: 1;
  transition: all 0.15s ease-in-out;
}

/* 
  Borders 
*/
.lg-border {
  padding: 1.5px;
  
  /* 1. WebKit Browsers (Chrome, Safari, Edge) */
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  
  /* 2. Standard Specification (Firefox, Modern Browsers) */
  mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  mask-composite: exclude;

  /* Visual Styles */
  box-shadow: 0 0 0 0.5px rgba(255,255,255,0.5) inset, 0 1px 3px rgba(255,255,255,0.25) inset, 0 1px 4px rgba(0,0,0,0.35);
  opacity: 0.2;
}

/* 
  Effects 
*/
.lg-hover-glow {
  background-image: radial-gradient(circle at 50% 0%, rgba(255,255,255,0.5) 0%, rgba(255,255,255,0) 50%);
  mix-blend-mode: overlay;
}
.lg-active-flash {
  background-image: radial-gradient(circle at 50% 0%, rgba(255,255,255,1) 0%, rgba(255,255,255,0) 80%);
  mix-blend-mode: overlay;
}
.lg-specular {
  background-image: radial-gradient(circle at 50% 0%, rgba(255,255,255,1) 0%, rgba(255,255,255,0) 100%);
  mix-blend-mode: overlay;
}
</style>
