<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a0ua-6bqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a0ua-6bqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:archive-arrow-down" {...props}></Icon>
