<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xmoi9_uye.css';
import '../../css/z/z31le5brx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="20.5" x2="20.5" y1="3" y2="21"/><rect class="xmoi9_uye"/><rect class="z31le5brx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:object-align-right" {...props}></Icon>
