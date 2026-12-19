<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e55kq6bby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e55kq6bby"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tv-3" {...props}></Icon>
