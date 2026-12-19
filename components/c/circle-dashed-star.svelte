<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wvs6eqbjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wvs6eqbjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-star" {...props}></Icon>
