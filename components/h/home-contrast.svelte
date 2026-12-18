<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iy_s_j3qp.css';
import '../../css/w/wt-2011-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iy_s_j3qp"/><path class="wt-2011-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-contrast" {...props}></Icon>
