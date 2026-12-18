<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/al8mucqsy.css';
import '../../css/s/shtiujbfz.css';
import '../../css/d/dfn05u9az.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="al8mucqsy"/><path class="shtiujbfz"/><rect class="dfn05u9az"/><line x1="7" x2="17" y1="6.5" y2="6.5"/><line x1="14.5" x2="17.5" y1="18" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chat-thread" {...props}></Icon>
