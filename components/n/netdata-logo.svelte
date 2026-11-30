<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vg72s7bqm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vg72s7bqm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:netdata-logo" {...props}></Icon>
