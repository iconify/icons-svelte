<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i8jlk7boi.css';
import '../../css/r/r4y_9vxip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i8jlk7boi"/><line x1="17.5" x2="21" y1="8.5" y2="8.5"/><path class="r4y_9vxip"/><line x1="11.5" x2="11.5" y1="11" y2="15.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:caulking-gun" {...props}></Icon>
