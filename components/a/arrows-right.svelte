<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jyliaqtnz.css';
import '../../css/l/l200w8bhw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="7" y2="7"/><path class="jyliaqtnz"/><line x1="4" x2="20" y1="17" y2="17"/><path class="l200w8bhw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-right" {...props}></Icon>
