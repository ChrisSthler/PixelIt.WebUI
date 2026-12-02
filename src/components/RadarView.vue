<template>
    <div class="radar-view">
        <div class="radar-view__status">
            <v-chip small :color="radar.connected ? (radar.presence ? 'success' : '') : 'error'" text-color="white" label>
                <v-icon left small>{{ radar.connected ? (radar.presence ? 'mdi-account' : 'mdi-account-off-outline') : 'mdi-lan-disconnect' }}</v-icon>
                {{ statusText }}
            </v-chip>
            <v-chip v-if="radar.connected && radar.moving" small label class="ml-2">
                <v-icon left small>mdi-run</v-icon>Moving
            </v-chip>
        </div>
        <svg :viewBox="`0 0 ${width} ${height}`" role="img" :aria-label="ariaLabel" class="radar-view__plot">
            <g class="radar-view__grid">
                <path v-for="ring in rings" :key="ring" :d="arc(ring)" fill="none" />
                <line :x1="origin.x" :y1="origin.y" :x2="ray(-60).x" :y2="ray(-60).y" />
                <line :x1="origin.x" :y1="origin.y" :x2="ray(0).x" :y2="ray(0).y" />
                <line :x1="origin.x" :y1="origin.y" :x2="ray(60).x" :y2="ray(60).y" />
                <text v-for="ring in rings" :key="'l' + ring" :x="origin.x + 3" :y="origin.y - ring * scale - 2">{{ ring / 1000 }} m</text>
            </g>
            <rect :x="origin.x - 6" :y="origin.y - 2" width="12" height="4" rx="1" class="radar-view__sensor" />
            <g v-for="(target, index) in targets" :key="index">
                <circle :cx="point(target).x" :cy="point(target).y" r="5" class="radar-view__target" :class="{ 'radar-view__target--moving': target.speed !== 0 }" />
                <text :x="point(target).x + 7" :y="point(target).y + 3" class="radar-view__label">{{ (target.distance / 1000).toFixed(2) }} m</text>
            </g>
        </svg>
        <ListInfo v-if="radar.connected" :items="items" />
        <p v-else class="text--secondary mb-0">No data from the LD2450. Check wiring (sensor TX → configured RX pin), power (5 V) and baud rate.</p>
    </div>
</template>

<script>
import ListInfo from './ListInfo';

const RANGE = 6000; // mm, LD2450 maximum detection range

export default {
    name: 'RadarView',
    components: { ListInfo },
    props: {
        radar: { type: Object, required: true },
    },
    data: () => ({
        width: 260,
        height: 140,
        rings: [2000, 4000, 6000],
    }),
    computed: {
        origin() {
            return { x: this.width / 2, y: this.height - 6 };
        },
        scale() {
            return (this.height - 14) / RANGE;
        },
        targets() {
            return Array.isArray(this.radar.targets) ? this.radar.targets : [];
        },
        statusText() {
            if (!this.radar.connected) return 'Sensor offline';
            return this.radar.presence ? 'Presence detected' : 'Nobody present';
        },
        ariaLabel() {
            return `Radar view with ${this.targets.length} target(s)`;
        },
        items() {
            return [
                { name: 'Targets', value: String(this.radar.targetCount || 0) },
                { name: 'Nearest distance', value: this.radar.distance ? `${(this.radar.distance / 1000).toFixed(2)} m` : '–' },
                ...this.targets.map((t, i) => ({
                    name: `Target ${i + 1}`,
                    value: `x ${t.x} mm, y ${t.y} mm, ${t.angle}°, ${t.speed} cm/s`,
                })),
            ];
        },
    },
    methods: {
        point(target) {
            const x = Math.max(-RANGE, Math.min(RANGE, target.x));
            const y = Math.max(0, Math.min(RANGE, target.y));
            return { x: this.origin.x + x * this.scale, y: this.origin.y - y * this.scale };
        },
        ray(degrees) {
            const r = RANGE * this.scale;
            const rad = (degrees * Math.PI) / 180;
            return { x: this.origin.x + Math.sin(rad) * r, y: this.origin.y - Math.cos(rad) * r };
        },
        arc(distance) {
            const r = distance * this.scale;
            const rad = Math.PI / 3; // ±60° field of view
            const start = { x: this.origin.x - Math.sin(rad) * r, y: this.origin.y - Math.cos(rad) * r };
            const end = { x: this.origin.x + Math.sin(rad) * r, y: this.origin.y - Math.cos(rad) * r };
            return `M ${start.x} ${start.y} A ${r} ${r} 0 0 1 ${end.x} ${end.y}`;
        },
    },
};
</script>

<style scoped>
.radar-view__status {
    margin-bottom: 8px;
}

.radar-view__plot {
    display: block;
    width: 100%;
    max-width: 420px;
    margin: 0 auto 8px;
}

.radar-view__grid path,
.radar-view__grid line {
    stroke: currentColor;
    stroke-opacity: 0.25;
    stroke-width: 1;
}

.radar-view__grid text {
    fill: currentColor;
    fill-opacity: 0.6;
    font-size: 8px;
}

.radar-view__sensor {
    fill: currentColor;
    fill-opacity: 0.7;
}

.radar-view__target {
    fill: #c36d2b;
}

.radar-view__target--moving {
    fill: #e53935;
}

.radar-view__label {
    fill: currentColor;
    font-size: 8px;
}
</style>
