<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rkoo7ifdl.css';
import '../../css/p/pg48ylb9x.css';
import '../../css/w/w9tv4db4b.css';
import '../../css/i/i13zg6b-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rkoo7ifdl"/><path class="pg48ylb9x"/><path class="w9tv4db4b"/><path class="i13zg6b-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:blend-filled" {...props}></Icon>
