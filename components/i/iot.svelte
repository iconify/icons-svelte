<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t0n-plppv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t0n-plppv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:iot" {...props}></Icon>
