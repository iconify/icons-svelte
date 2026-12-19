<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mp90ipiut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mp90ipiut"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-down-up" {...props}></Icon>
