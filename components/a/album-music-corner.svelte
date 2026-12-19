<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yin-e6h0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yin-e6h0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:album-music-corner" {...props}></Icon>
