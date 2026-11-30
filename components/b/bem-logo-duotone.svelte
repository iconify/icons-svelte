<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pno-gxlxi.css';
import '../../css/s/slcr1fbxk.css';
import '../../css/x/x88p4cb9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="pno-gxlxi"><rect class="slcr1fbxk"/><path class="x88p4cb9d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bem-logo-duotone" {...props}></Icon>
