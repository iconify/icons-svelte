<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/en7tnyb0d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="en7tnyb0d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-yen" {...props}></Icon>
