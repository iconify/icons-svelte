<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t16s95bxo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t16s95bxo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-percent" {...props}></Icon>
