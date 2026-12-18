<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pc2swzbxe.css';
import '../../css/w/w30ggbbew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pc2swzbxe"/><path class="w30ggbbew"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:paint-brush-duo-stroke" {...props}></Icon>
