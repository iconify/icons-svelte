<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/ky0ba6bpm.css';
import '../../css/l/lnyymukzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ky0ba6bpm"/><line x1="12.09" x2="4.5" y1="10.41" y2="18"/><rect class="lnyymukzi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:build" {...props}></Icon>
