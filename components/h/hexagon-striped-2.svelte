<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/taao9vowc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="taao9vowc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-striped-2" {...props}></Icon>
