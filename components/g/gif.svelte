<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfuyqj3rc.css';
import '../../css/v/vcynvubjy.css';
import '../../css/q/q3ohzhoct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sfuyqj3rc"/><path class="vcynvubjy"/><line x1="12.5" x2="12.5" y1="8.25" y2="15.75"/><path class="q3ohzhoct"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gif" {...props}></Icon>
