<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in0-74bja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="in0-74bja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-outline" {...props}></Icon>
