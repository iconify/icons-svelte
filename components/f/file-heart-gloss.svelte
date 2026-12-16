<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y8u4_r4ut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y8u4_r4ut"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-heart-gloss" {...props}></Icon>
