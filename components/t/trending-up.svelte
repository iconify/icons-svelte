<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5s0rvfgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5s0rvfgs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:trending-up" {...props}></Icon>
