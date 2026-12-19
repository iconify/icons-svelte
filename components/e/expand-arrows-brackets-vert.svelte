<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a41xviano.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a41xviano"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrows-brackets-vert" {...props}></Icon>
