<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wbr7r0bpz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wbr7r0bpz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:square" {...props}></Icon>
