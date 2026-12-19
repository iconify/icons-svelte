<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qjl0-e3_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qjl0-e3_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-down-left" {...props}></Icon>
