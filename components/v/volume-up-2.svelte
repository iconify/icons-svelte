<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nlw1a86ru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nlw1a86ru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:volume-up-2" {...props}></Icon>
