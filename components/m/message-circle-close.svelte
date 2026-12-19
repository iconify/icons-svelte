<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cpbi01bac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cpbi01bac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-close" {...props}></Icon>
