<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zb7fdkb_g.css';
import '../../css/y/yssow-b-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zb7fdkb_g"/><line x1="11" x2="20.75" y1="11.25" y2="7.5"/><line x1="11" x2="21" y1="11.25" y2="10"/><line x1="13" x2="15.5" y1="10.48" y2="7.75"/><circle class="yssow-b-l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ski-jumping" {...props}></Icon>
