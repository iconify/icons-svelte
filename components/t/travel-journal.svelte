<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ojpz3cbsj.css';
import '../../css/g/gq8fb1bgz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ojpz3cbsj"/><line x1="7.5" x2="7.5" y1="2.75" y2="21.25"/><path class="gq8fb1bgz"/><line x1="10.5" x2="16" y1="17" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:travel-journal" {...props}></Icon>
