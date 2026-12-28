<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x3m-8ab3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x3m-8ab3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-horizontal-space-between" {...props}></Icon>
