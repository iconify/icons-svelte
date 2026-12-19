<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k1o2_3b1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k1o2_3b1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sd-card-play" {...props}></Icon>
