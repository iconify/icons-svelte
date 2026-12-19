<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ucj2j5bxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ucj2j5bxz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-up-s" {...props}></Icon>
