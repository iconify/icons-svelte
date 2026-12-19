<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wgsh0jbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wgsh0jbzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-nested" {...props}></Icon>
