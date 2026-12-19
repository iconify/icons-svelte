<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/upotv9bap.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="upotv9bap"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:instagram-bold" {...props}></Icon>
