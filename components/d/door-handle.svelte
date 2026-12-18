<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z7rj4dmbp.css';
import '../../css/d/didspebvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="z7rj4dmbp"/><path class="didspebvs"/><line x1="7.5" x2="7.5" y1="14.75" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:door-handle" {...props}></Icon>
