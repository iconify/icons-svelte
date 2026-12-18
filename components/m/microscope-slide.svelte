<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p91htkxky.css';
import '../../css/v/vv0u9-ufy.css';
import '../../css/k/k5cuun4bu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="p91htkxky"/><line x1="6.5" x2="6.5" y1="7" y2="17"/><rect class="vv0u9-ufy"/><circle class="k5cuun4bu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:microscope-slide" {...props}></Icon>
