<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxtadibcs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nxtadibcs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-left-2-broken" {...props}></Icon>
