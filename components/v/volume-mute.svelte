<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mrrauabqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mrrauabqo"/><line x1="15.5" x2="20.5" y1="9.5" y2="14.5"/><line x1="20.5" x2="15.5" y1="9.5" y2="14.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:volume-mute" {...props}></Icon>
