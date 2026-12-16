<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zphv998xq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zphv998xq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:claude-code" {...props}></Icon>
