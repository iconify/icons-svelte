<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/us771duwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="us771duwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:space" {...props}></Icon>
