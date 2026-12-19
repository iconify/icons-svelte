<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c9g-cnwtg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c9g-cnwtg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-brackets-square-dot" {...props}></Icon>
