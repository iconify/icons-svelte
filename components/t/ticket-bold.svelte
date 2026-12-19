<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ntkh1ib-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ntkh1ib-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-bold" {...props}></Icon>
