<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s8ryg-6gb.css';
import '../../css/r/regqetxde.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s8ryg-6gb"/><rect class="regqetxde"/><line x1="18.5" x2="14.5" y1="16.75" y2="7"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-stand" {...props}></Icon>
