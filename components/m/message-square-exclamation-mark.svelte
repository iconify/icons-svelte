<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rdz-yh62o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rdz-yh62o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-exclamation-mark" {...props}></Icon>
