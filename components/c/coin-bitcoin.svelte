<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/b/bbftnup9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><path class="bbftnup9f"/><line x1="9.75" x2="9.75" y1="7.5" y2="16.5"/><line x1="11.75" x2="11.75" y1="5.75" y2="7.5"/><line x1="11.75" x2="11.75" y1="16.5" y2="18.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coin-bitcoin" {...props}></Icon>
