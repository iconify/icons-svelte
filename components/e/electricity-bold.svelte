<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/asl177w7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="asl177w7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:electricity-bold" {...props}></Icon>
