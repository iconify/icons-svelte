<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t7i7_pbau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t7i7_pbau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-dollar" {...props}></Icon>
