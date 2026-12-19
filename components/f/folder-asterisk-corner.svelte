<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kaok1lb-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kaok1lb-p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-asterisk-corner" {...props}></Icon>
