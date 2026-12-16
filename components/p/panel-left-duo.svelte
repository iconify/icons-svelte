<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o1n1x0bov.css';
import '../../css/e/e_twje2zk.css';
import '../../css/l/lg-8n1num.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o1n1x0bov wm-a"/><path class="e_twje2zk wm-a"/><path class="lg-8n1num"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:panel-left-duo" {...props}></Icon>
