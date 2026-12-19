<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3u2u_bds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3u2u_bds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-dashed" {...props}></Icon>
