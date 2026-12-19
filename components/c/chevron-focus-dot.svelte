<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6djt1brn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6djt1brn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-focus-dot" {...props}></Icon>
