<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/avmy4gisb.css';
import '../../css/q/qu_xg1bkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="avmy4gisb"/><line x1="12" x2="12" y1="9" y2="12.75"/><circle class="qu_xg1bkk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:alert-triangle" {...props}></Icon>
