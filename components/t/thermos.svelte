<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x7o1r2b7j.css';
import '../../css/m/mrlsfmblc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x7o1r2b7j"/><rect class="mrlsfmblc"/><line x1="7" x2="17" y1="11.5" y2="11.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:thermos" {...props}></Icon>
