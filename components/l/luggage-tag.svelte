<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kn9_7db9d.css';
import '../../css/y/yafwqygrd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kn9_7db9d"/><line x1="9.5" x2="14.5" y1="10.25" y2="10.25"/><path class="yafwqygrd"/><line x1="8.5" x2="15.5" y1="14.5" y2="14.5"/><line x1="8.5" x2="13" y1="17.75" y2="17.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:luggage-tag" {...props}></Icon>
