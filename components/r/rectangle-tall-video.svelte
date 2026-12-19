<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z4s5nhbek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z4s5nhbek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-tall-video" {...props}></Icon>
