<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zpalj2blb.css';
import '../../css/p/pg6gwubkh.css';
import '../../css/s/s5viyubzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zpalj2blb"/><rect class="pg6gwubkh"/><path class="s5viyubzo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cable-tie" {...props}></Icon>
