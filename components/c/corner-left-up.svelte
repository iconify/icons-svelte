<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ig3yy-brq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ig3yy-brq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-left-up" {...props}></Icon>
