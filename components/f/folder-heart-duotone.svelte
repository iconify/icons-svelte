<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fq444wb_z.css';
import '../../css/e/eovktwpbq.css';
import '../../css/z/zmo17s74k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fq444wb_z"/><path class="eovktwpbq"/><path class="zmo17s74k"/><path class="eovktwpbq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-heart-duotone" {...props}></Icon>
