<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lrc-po0ln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lrc-po0ln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nim-logo-filled" {...props}></Icon>
