<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tcclptbmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tcclptbmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:crown-twotone" {...props}></Icon>
