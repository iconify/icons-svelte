<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ki8a-9boc.css';
import '../../css/i/izui2actp.css';
import '../../css/n/nf4disq_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ki8a-9boc"/><path class="izui2actp"/><path class="nf4disq_m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudy-night-filled" {...props}></Icon>
