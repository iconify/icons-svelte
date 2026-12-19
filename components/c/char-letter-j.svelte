<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tx-6czbui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tx-6czbui"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-j" {...props}></Icon>
