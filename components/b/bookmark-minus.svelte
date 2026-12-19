<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xvo-cmpyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xvo-cmpyq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bookmark-minus" {...props}></Icon>
