<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qm7nq3b2a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qm7nq3b2a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-off" {...props}></Icon>
