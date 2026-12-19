<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frufs1g3n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="frufs1g3n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-plus-corner" {...props}></Icon>
