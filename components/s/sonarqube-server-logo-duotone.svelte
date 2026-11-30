<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pno-gxlxi.css';
import '../../css/s/slcr1fbxk.css';
import '../../css/b/bq_cb6blh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="pno-gxlxi"><rect class="slcr1fbxk"/><path class="bq_cb6blh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sonarqube-server-logo-duotone" {...props}></Icon>
