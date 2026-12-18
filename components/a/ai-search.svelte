<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/st-cfobvf.css';
import '../../css/o/ov-j81gyz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="st-cfobvf"/><line x1="15.8" x2="20.75" y1="15.8" y2="20.75"/><path class="ov-j81gyz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ai-search" {...props}></Icon>
