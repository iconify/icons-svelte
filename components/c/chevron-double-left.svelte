<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5qqlo8mx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5qqlo8mx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-left" {...props}></Icon>
