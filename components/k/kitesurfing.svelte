<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mid7zccim.css';
import '../../css/v/vcu02ibun.css';
import '../../css/e/e6d13mbxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mid7zccim"/><circle class="vcu02ibun"/><path class="e6d13mbxy"/><line x1="11.5" x2="20.75" y1="20.25" y2="18.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:kitesurfing" {...props}></Icon>
