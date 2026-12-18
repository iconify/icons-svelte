<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w91sorjtc.css';
import '../../css/k/k18m3dbjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="w91sorjtc"/><path class="k18m3dbjh"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sit-up" {...props}></Icon>
