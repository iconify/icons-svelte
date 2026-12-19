<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rnmcc68gq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rnmcc68gq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:smartphone-6" {...props}></Icon>
