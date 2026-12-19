<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdxq6uqua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdxq6uqua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-dot-corner" {...props}></Icon>
