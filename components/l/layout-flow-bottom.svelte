<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oz4egsb9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oz4egsb9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-flow-bottom" {...props}></Icon>
