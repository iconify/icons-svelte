<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/laaebfhia.css';
import '../../css/w/wgc2-ab4w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="laaebfhia"/><line x1="8.5" x2="8.5" y1="5" y2="19"/><line x1="2.5" x2="21.5" y1="11" y2="11"/><path class="wgc2-ab4w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gift-card-plus" {...props}></Icon>
