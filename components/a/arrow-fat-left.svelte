<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i9u34k08k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i9u34k08k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-fat-left" {...props}></Icon>
