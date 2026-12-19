<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lrum1wywb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lrum1wywb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-right-l" {...props}></Icon>
