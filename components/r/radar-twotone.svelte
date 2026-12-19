<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tkj_-vbyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tkj_-vbyt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:radar-twotone" {...props}></Icon>
