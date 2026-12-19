<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l6_m9_tjf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l6_m9_tjf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-grouped-bar-no-axes" {...props}></Icon>
