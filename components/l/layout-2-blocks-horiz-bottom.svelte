<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fbpbt0ile.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fbpbt0ile"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-blocks-horiz-bottom" {...props}></Icon>
