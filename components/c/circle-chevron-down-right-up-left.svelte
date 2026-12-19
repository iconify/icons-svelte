<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lmrg05rxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lmrg05rxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-down-right-up-left" {...props}></Icon>
