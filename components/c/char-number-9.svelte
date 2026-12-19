<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d_ko4qzrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d_ko4qzrx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-9" {...props}></Icon>
