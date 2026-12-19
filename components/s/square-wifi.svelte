<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l06nahi1t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l06nahi1t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-wifi" {...props}></Icon>
