<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q44o_gbfc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q44o_gbfc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-line-open" {...props}></Icon>
