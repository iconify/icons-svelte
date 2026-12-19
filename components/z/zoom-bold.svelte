<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pp6_pqf-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pp6_pqf-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:zoom-bold" {...props}></Icon>
