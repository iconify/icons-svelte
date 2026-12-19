<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/skz3wxbsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="skz3wxbsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-diamond" {...props}></Icon>
