<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v1n1o8beg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v1n1o8beg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-horiz-wrap-right" {...props}></Icon>
