<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nmluq1ayy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nmluq1ayy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rotate-y-cw" {...props}></Icon>
