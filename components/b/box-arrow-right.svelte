<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f-zjo8k1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f-zjo8k1z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-arrow-right" {...props}></Icon>
