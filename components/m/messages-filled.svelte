<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ybtk1mxab.css';
import '../../css/v/vm4_2sb9v.css';
import '../../css/x/xj9t5hb2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ybtk1mxab"/><path class="vm4_2sb9v"/><path class="xj9t5hb2n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:messages-filled" {...props}></Icon>
