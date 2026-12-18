<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vyccugbkl.css';
import '../../css/g/g7dnpyb2m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vyccugbkl"/><line x1="7.5" x2="16.5" y1="12.5" y2="12.5"/><path class="g7dnpyb2m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:top-hat" {...props}></Icon>
