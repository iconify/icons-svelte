<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5msdlbvx.css';
import '../../css/x/xomsf6buj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="c5msdlbvx"/><path class="xomsf6buj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:app-window-mac-x-filled" {...props}></Icon>
