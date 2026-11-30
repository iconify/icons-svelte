<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h3x639bam.css';
import '../../css/o/ojh1t1bwj.css';
import '../../css/h/hx_sx9aal.css';
import '../../css/f/f8o68ybuf.css';
import '../../css/l/l8tifobns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h3x639bam"/><path class="ojh1t1bwj"/><path class="ojh1t1bwj"/><path class="hx_sx9aal"/><path class="f8o68ybuf"/><path class="l8tifobns"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-archive-duotone" {...props}></Icon>
