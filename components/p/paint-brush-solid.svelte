<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e0x09pyhz.css';
import '../../css/t/ttv1qwbjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e0x09pyhz"/><path class="ttv1qwbjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:paint-brush-solid" {...props}></Icon>
