<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nt20fqbwg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nt20fqbwg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:video-album" {...props}></Icon>
