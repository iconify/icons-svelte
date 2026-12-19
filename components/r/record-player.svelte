<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/onm6bqb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="onm6bqb_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:record-player" {...props}></Icon>
