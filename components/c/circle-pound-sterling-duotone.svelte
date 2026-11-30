<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n1xnc4fyw.css';
import '../../css/g/gi06f9byz.css';
import '../../css/p/pim7erfmu.css';
import '../../css/u/uimfufecn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n1xnc4fyw"/><path class="n1xnc4fyw"/><path class="gi06f9byz"/><path class="pim7erfmu"/><path class="uimfufecn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:circle-pound-sterling-duotone" {...props}></Icon>
