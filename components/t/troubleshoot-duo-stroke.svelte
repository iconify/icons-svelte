<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0200--8n.css';
import '../../css/z/z-12d-87v.css';
import '../../css/v/vrmvnv57k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0200--8n"/><path class="z-12d-87v"/><path class="vrmvnv57k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:troubleshoot-duo-stroke" {...props}></Icon>
