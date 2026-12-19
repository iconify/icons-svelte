<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k-nx5mdwl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k-nx5mdwl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-hash" {...props}></Icon>
