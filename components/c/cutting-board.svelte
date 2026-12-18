<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n0zzhrbhf.css';
import '../../css/h/hzts-rb0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n0zzhrbhf"/><circle class="hzts-rb0q"/><line x1="6.5" x2="10.5" y1="9.5" y2="9.5"/><line x1="8" x2="12.5" y1="13" y2="13"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cutting-board" {...props}></Icon>
