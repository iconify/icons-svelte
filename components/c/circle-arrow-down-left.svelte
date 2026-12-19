<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fu13sibym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fu13sibym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-down-left" {...props}></Icon>
