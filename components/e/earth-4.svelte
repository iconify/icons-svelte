<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cx5f05p8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cx5f05p8y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-4" {...props}></Icon>
