<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gpqlajb2w.css';
import '../../css/t/ttv1qwbjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gpqlajb2w"/><path class="ttv1qwbjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:paint-brush-duo-solid" {...props}></Icon>
