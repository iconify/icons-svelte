<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kn_hf1pmj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kn_hf1pmj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-octagon" {...props}></Icon>
