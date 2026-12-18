<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bvpiawbws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bvpiawbws"/><line x1="11" x2="10" y1="18.5" y2="21"/><line x1="14.5" x2="13.5" y1="18.5" y2="21"/><line x1="18" x2="17" y1="18.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-moon-rain" {...props}></Icon>
