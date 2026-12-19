<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yn_m33bzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yn_m33bzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-triangle" {...props}></Icon>
