<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rzjeq1b3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rzjeq1b3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-in-up-right" {...props}></Icon>
