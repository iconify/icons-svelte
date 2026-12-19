<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r73sc1vuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r73sc1vuk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paperclip-bold" {...props}></Icon>
