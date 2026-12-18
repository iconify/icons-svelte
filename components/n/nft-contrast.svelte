<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zc7gyrblk.css';
import '../../css/m/maa6l_03k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zc7gyrblk"/><path class="maa6l_03k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:nft-contrast" {...props}></Icon>
