<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rcsg1dgiw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rcsg1dgiw"/><line x1="12" x2="12" y1="11.5" y2="19"/><line x1="7.75" x2="9.75" y1="15.25" y2="15.25"/><line x1="14.25" x2="16.25" y1="15.25" y2="15.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:vest" {...props}></Icon>
