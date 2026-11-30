<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lv05-nswh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lv05-nswh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:exercism-logo" {...props}></Icon>
