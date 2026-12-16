<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vbxc8abdu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vbxc8abdu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-terminal-solid" {...props}></Icon>
