<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s50zpsb6x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s50zpsb6x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-twotone" {...props}></Icon>
