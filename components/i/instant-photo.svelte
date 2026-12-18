<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ehe-29bek.css';
import '../../css/x/xyut9u71m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ehe-29bek"/><rect class="xyut9u71m"/><line x1="9.5" x2="14.5" y1="18.25" y2="18.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:instant-photo" {...props}></Icon>
