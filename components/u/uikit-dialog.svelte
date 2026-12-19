<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cd39_fbah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cd39_fbah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-dialog" {...props}></Icon>
