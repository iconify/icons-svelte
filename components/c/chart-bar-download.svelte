<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cc3b-fdfh.css';
import '../../css/g/g1mgpswpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cc3b-fdfh"/><line x1="8.5" x2="8.5" y1="16.5" y2="12.5"/><path class="g1mgpswpp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-bar-download" {...props}></Icon>
