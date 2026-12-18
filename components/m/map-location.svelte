<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/b/bueohwb1z.css';
import '../../css/m/mc8zhcomf.css';
import '../../css/i/izq57abyq.css';
import '../../css/k/kq_a2ynti.css';
import '../../css/y/yh0chbzbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="bueohwb1z"/><path class="mc8zhcomf"/><path class="izq57abyq"/><path class="kq_a2ynti"/><path class="yh0chbzbb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:map-location" {...props}></Icon>
