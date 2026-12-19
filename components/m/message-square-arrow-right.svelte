<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bl0oetbot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bl0oetbot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-arrow-right" {...props}></Icon>
