<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxecwvbjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cxecwvbjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-text-to-video" {...props}></Icon>
