<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-s07u6gn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-s07u6gn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-compass" {...props}></Icon>
