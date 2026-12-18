<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xl9kykb9x.css';
import '../../css/o/ok219mbzl.css';
import '../../css/j/jzcm0vbrk.css';
import '../../css/g/gip1qbbcn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xl9kykb9x"/><rect class="ok219mbzl"/><rect class="jzcm0vbrk"/><line x1="12" x2="12" y1="7.5" y2="12"/><path class="gip1qbbcn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:org-chart" {...props}></Icon>
