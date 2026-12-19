<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ch09t93bb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ch09t93bb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-overlap-dots" {...props}></Icon>
