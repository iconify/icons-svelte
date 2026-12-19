<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f85lc-k9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f85lc-k9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-close" {...props}></Icon>
