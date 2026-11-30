<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8g1rbz8s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8g1rbz8s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:koyeb-logo" {...props}></Icon>
