<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/issidgbdg.css';
import '../../css/r/rx1m89b4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="issidgbdg"/><path class="rx1m89b4a"/><line x1="10" x2="14" y1="18" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:power-bank" {...props}></Icon>
