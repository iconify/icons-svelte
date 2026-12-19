<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sfq1mxd2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sfq1mxd2b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-map-pin" {...props}></Icon>
