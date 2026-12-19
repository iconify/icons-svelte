<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ot88rr5rm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ot88rr5rm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-count" {...props}></Icon>
