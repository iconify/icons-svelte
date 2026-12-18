<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/m/mqw7u7i_k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><path class="mqw7u7i_k"/><line x1="3" x2="8.5" y1="12" y2="12"/><line x1="15.5" x2="21" y1="12" y2="12"/><line x1="12" x2="12" y1="15.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:autopilot" {...props}></Icon>
