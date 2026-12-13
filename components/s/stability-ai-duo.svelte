<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzmt7vbsi.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oeo_9mbue.css';
import '../../css/m/m5ldgh93o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzmt7vbsi secondary"/><g class="dt0cm9dhy primary"><path class="oeo_9mbue"/><path class="m5ldgh93o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stability-ai-duo" {...props}></Icon>
