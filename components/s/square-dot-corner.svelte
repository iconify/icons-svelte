<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e4yq3cbsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e4yq3cbsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-dot-corner" {...props}></Icon>
