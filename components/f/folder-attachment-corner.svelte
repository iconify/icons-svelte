<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vp2mgqo3n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vp2mgqo3n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-attachment-corner" {...props}></Icon>
