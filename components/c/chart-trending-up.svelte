<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kz7uwcbwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kz7uwcbwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-trending-up" {...props}></Icon>
