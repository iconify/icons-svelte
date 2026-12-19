<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ies8eee4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ies8eee4u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:confirm-s" {...props}></Icon>
