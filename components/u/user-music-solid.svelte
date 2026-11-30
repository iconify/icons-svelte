<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ncsu24daa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ncsu24daa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:user-music-solid" {...props}></Icon>
