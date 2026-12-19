<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uhc3ovbhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uhc3ovbhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-shield-corner" {...props}></Icon>
