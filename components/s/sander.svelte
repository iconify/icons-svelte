<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l9dq7nbef.css';
import '../../css/j/jjppvfuey.css';
import '../../css/o/ovhnv2a6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="l9dq7nbef"/><path class="jjppvfuey"/><path class="ovhnv2a6l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sander" {...props}></Icon>
