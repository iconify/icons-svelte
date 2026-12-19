<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zbe7fiy0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zbe7fiy0n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-double-up" {...props}></Icon>
