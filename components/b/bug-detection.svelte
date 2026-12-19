<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qpd8zabod.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qpd8zabod"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bug-detection" {...props}></Icon>
