<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/buim_pb5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="buim_pb5j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="codex:video-off" {...props}></Icon>
