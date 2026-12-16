<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wwrs2obzm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wwrs2obzm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:map-pinned-gloss" {...props}></Icon>
