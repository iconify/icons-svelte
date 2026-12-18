<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/emb5gsb9d.css';
import '../../css/y/yd5prybti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="emb5gsb9d"/><line x1="8.5" x2="15.5" y1="11" y2="11"/><path class="yd5prybti"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tab-lock" {...props}></Icon>
