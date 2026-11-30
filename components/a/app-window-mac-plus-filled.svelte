<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xantlpb-u.css';
import '../../css/z/zoxpwbb0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="xantlpb-u"/><path class="zoxpwbb0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:app-window-mac-plus-filled" {...props}></Icon>
