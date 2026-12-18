<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="9" x2="9" y1="7.5" y2="16.5"/><line x1="15" x2="15" y1="7.5" y2="16.5"/><line x1="9" x2="15" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:helipad" {...props}></Icon>
