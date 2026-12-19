<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bgl0h5b4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bgl0h5b4s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-check" {...props}></Icon>
