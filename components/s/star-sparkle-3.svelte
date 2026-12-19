<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qg4g-0bpk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qg4g-0bpk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-sparkle-3" {...props}></Icon>
